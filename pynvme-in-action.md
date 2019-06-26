# 实战pynvme

![pynvme logo](./logo.jpg)

[上一篇文章](introduction.md)我们介绍了pynvme的需求和设计，以及一些脚本示例。这位煎饼大侠到底能不能打，怎么打？且听本文分解。

## 安装

pynvme在Linux上通过编译源代码安装，推荐使用Fedora29或CentOS8。首先下载源代码：
```shell
git clone https://github.com/cranechu/pynvme
```
然后编译：
```shell
cd pynvme
./install.sh
```
最终能得到类似*nvme.cpython-37m-x86_64-linux-gnu.so*的二进制库文件，我们称之为nvme驱动库。我们在Python脚本中可以通过import来引入pynvme的驱动库：
```python
import nvme as d
```

## 接口

在Python脚本中引入nvme驱动库之后，就可以开始使用pynvme提供的类和方法了。可以在Python中通过help()查看这些类和方法的docstring文档。使用VSCode编辑时，也可以看到当前类和方法的文档。

### Controller
![NVMe Controller from NVMe spec](./controller.png)

要操作一个NVMe设备，首先要获取其Controller对象。
```python
import nvme as d
nvme0 = d.Controller(b'01:00.0')
```
创建Controller对象需要用到的参数是该NVMe设备的PCI地址。这个PCI地址可以通过命令lspci获得。请务必获取待测NVMe设备的正确的PCI地址！
```shell
lspci
# 01:00.0 Non-Volatile memory controller: Lite-On Technology Corporation Device 2300 (rev 01)
```
通过下标操作，可以读写待测设备BAR空间里面的NVMe寄存器。
```python
hex(nvme0[0x1c])  # CSTS register, e.g.: '0x1'
```
我们可以向NVMe Controller发送admin命令，譬如：
```python
nvme0.getfeatures(7)
```
NVMe的命令是异步执行的，所以我们要等待命令的完成。
```python
nvme0.waitdone(1)
```
或者使用这种写法来发送并回收一条命令：
```python
nvme0.getfeatures(7).waitdone()
```
pynvme支持命令的回调函数。当命令完成时，该回调函数会被执行。
```python
def getfeatures_cb(cdw0, status):
    logging.info(f"get the status: {cdw0}")
nvme0.getfeatures(0x07, cb=getfeatures_cb).waitdone()
```
我们也可以发送identify命令。
```python
buf = d.Buffer(4096, 'controller identify data')
nvme0.identify(buf, 0, 1).waitdone()
logging.info("model number: %s" % buf[24:63, 24])
```
或者通过id_data方法来简化操作：
```python
logging.info("model number: %s" % nvme0.id_data(63, 24, str))
```
pynvme支持NVMe协议规定的大部分命令。除此之外，pynvme还可以发送任意命令，譬如非法命令或VS命令：
```python
nvme0.send_cmd(0xff).waitdone()
```
Controller可以被reset，通过写寄存器CC.EN实现。
```python
nvme0.reset()
```
另外，pynvme还在Controller类中提供了一些utility方法，譬如downfw可以将指定的文件作为固件下载到NVMe设备。
```python
nvme0.downfw('path/to/firmware_image_file')
```
上面的reset和downfw方法并不是NVMe命令，所以不需要为他们调用waitdone方法。

NVMe还有一个比较特殊的命令：asynchorous event request (AER)。该命令被发出后，一直等到NVMe设备出现某些错误或者特定事件才会返回。由于无法完全准确预期AER的返回，所以AER由驱动程序在Controller初始化的时候就全部发出，当AER返回时pynvme会产生Warning。如果脚本需要处理AER返回，需要通过aer的fixture来注册回调函数。该回调函数在测试函数执行完毕后会自动注销。AER返回后，驱动程序会自动发出新的AER命令。
```python
def test_sanitize(nvme0, nvme0n1, buf, aer):
    if nvme0.id_data(331, 328) == 0:
        warnings.warn("sanitize operation is not supported")
        return

    def cb(cdw0, status):
        logging.info("aer cb in script: 0x%x, 0x%x" % (cdw0, status))
    aer(cb)
    
    logging.info("supported sanitize operation: %d" % nvme0.id_data(331, 328))
    nvme0.sanitize().waitdone()

    # sanitize status log page
    nvme0.getlogpage(0x81, buf, 20).waitdone()
    while buf.data(3, 2) & 0x7 != 1:  # sanitize is not completed
        progress = buf.data(1, 0)*100//0xffff
        sg.OneLineProgressMeter('sanitize progress', progress, 100,
                                'progress', orientation='h')
        nvme0.getlogpage(0x81, buf, 20).waitdone()
        time.sleep(1)
```
下面是执行该测试的log。可以看到，sanitize结束后触发了AER，并最终调用了脚本注册的AER回调函数。
```shell
cwd: /home/cranechu/pynvme/
cmd: sudo python3 -B -m pytest --color=yes --pciaddr=01:00.0 'scripts/utility_test.py::test_sanitize'

======================================= test session starts =======================================
platform linux -- Python 3.7.3, pytest-4.3.1, py-1.8.0, pluggy-0.9.0 -- /usr/bin/python3
cachedir: .pytest_cache
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.6.1
collected 1 item                                                                                  

scripts/utility_test.py::test_sanitize 
----------------------------------------- live log setup ------------------------------------------
[2019-05-28 22:55:34.394] INFO pciaddr(19): running tests on DUT 01:00.0
------------------------------------------ live log call ------------------------------------------
[2019-05-28 22:55:35.092] INFO test_sanitize(73): supported sanitize operation: 2
[2019-05-28 22:55:35.093] INFO test_sanitize(74): sanitize, option 2
[2019-05-28 22:55:41.288] WARNING test_sanitize(82): AER triggered, dword0: 0x810106
[2019-05-28 22:55:41.289] INFO cb(70): aer cb in script: 0x810106, 0x1
PASSED                                                                                      [100%]
---------------------------------------- live log teardown ----------------------------------------
[2019-05-28 22:55:42.292] INFO script(33): test duration: 7.200 sec


======================================== warnings summary =========================================
scripts/utility_test.py::test_sanitize
  /home/cranechu/pynvme/scripts/utility_test.py:82: UserWarning: AER notification is triggered
    nvme0.getlogpage(0x81, buf, 20).waitdone()

-- Docs: https://docs.pytest.org/en/latest/warnings.html
============================== 1 passed, 1 warnings in 8.28 seconds ===============================
```

### Buffer

pynvme驱动通过DMA方式来和NVMe设备传送数据，所以pynvme需要知道数据buffer的DMA地址，并且保证buffer所在的内存页不会被OS重新映射或换出。SPDK/DPDK提供了此类内存的分配接口，pynvme将其封装为Buffer类。通过创建Buffer对象来分配DMA内存，在参数中指定buffer大小的字节数。通过下标操作，可以访问buffer的数据。
```python
buf = d.Buffer(512)
nvme.identify(buf).waitdone()
# now, the buf contains the identify data
print(buf[0:4])
```

### Qpair

在创建Controller对象的时候，会自动创建admin Qpair，所以我们可以直接通过Controller发送admin命令。但是发送IO命令的IO Qpair，我们则需要显式地创建。
```python
qpair = d.Qpair(nvme0, 10)
```
创建Qpair对象的时候需要提供Controller对象（是的，我们以后会提供对多controller的支持），以及该Qpair的队列深度。pynvme在创建Qpair对象的时候，会自动使能MSIx。脚本可以通过一系列msix_\*方法来控制和检查中断，也可以实现对中断聚合的测试。关于MSIx中断，请参考NVMe和PCIe相关文档。
```python
q = d.Qpair(nvme0, 8)
q.msix_clear()
assert not q.msix_isset()
nvme0n1.read(q, buf, 0, 1)  # we will explain nvme0n1 later
time.sleep(1)
assert q.msix_isset()
q.waitdone()
```
发出IO命令之后，我们也需要调用waitdone来回收这条命令。这时需要调用Qpair对象的waitdone方法。

请注意，IO Qpair上中断的检查不是必须的。pynvme采用轮询的方式检查IO状态，不论有没有检查中断，甚至有没有中断产生，都不会影响waitdone回收已经返回的命令。

对于admin命令，pynvme会在回收命令之前自动检查中断的状态（因为admin queue上的中断不会被聚合）。

### Namespace

![NVMe Controller from NVMe spec](./controller.png)

NVMe的IO命令必须操作在Namespace之上，所以在发送IO命令之前，我们还需要创建Namespace对象。
```python
nvme0n1 = d.Namespace(nvme0, nsid=1)
```
现在大部分PCIe NVMe SSD都只有一个namespace，测试这样的设备时，可以省略上面的第二个参数。有了Namespace对象和Qpair对象，我们就可以发送IO命令了。
```python
nvme0n1.write(qpair, buf, 0).waitdone()
```
在发送dsm/deallocate (e.g. trim) 命令之前，需要构造的dsm range buffer。
```python
nvme0 = d.Controller(b'01:00.0')
buf = d.Buffer(4096)
qpair = d.Qpair(nvme0, 8)
nvme0n1 = d.Namespace(nvme0)
buf.set_dsm_range(0, 0, 8)
buf.set_dsm_range(1, 8, 64)
nvme0n1.dsm(qpair, buf, 2).waitdone()
```
和admin命令一样，我们也可以发送任意IO命令。
```python
nvme0n1.send_cmd(0xff, qpair, buf, nsid, 1, 2, 3).waitdone()
```
和admin命令一样，所有IO命令也支持回调函数，也可以通过id_data访问namespace的identify数据。这些不再赘述。

在测试SSD的时候，我们经常需要大量读写NVMe设备，有时也需要做各种performance测试。如果在脚本中发送每一条IO命令，性能肯定非常差。为此，我们在namespace对象中提供了ioworker方法。

### IOWorker

在调用ioworker方法的时候，类似fio，需要提供IO的地址等信息。pynvme会创建新的进程，并在新的进程中创建新的IO Qpair，根据提供的地址信息来发送读写命令。调用ioworker之后，脚本只需要启动并等待ioworker完成指定的读写任务。
```python
r = nvme0n1.ioworker(io_size=8, lba_align=16, lba_random=True, 
                     qdepth=16, read_percentage=0, time=2).start().close()
logging.info(r)
```
上面这个ioworker会创建一个深度为16的Qpair，发送随机地址的写命令。每个IO大小是8个LBA，并且每个IO的起始地址对齐在16个LBA的地方，持续发2秒钟。也可以用with来实现这个ioworker。
```python
def test_ioworker_with_temperature(nvme0, nvme0n1):
    smart_log = d.Buffer(512, "smart log")
    with nvme0n1.ioworker(io_size=8, lba_align=16,
                          lba_random=True, qdepth=16,
                          read_percentage=0, time=30):
        for i in range(40):
            nvme0.getlogpage(0x02, smart_log, 512).waitdone()
            ktemp = smart_log.data(2, 1)
            logging.info("temperature: %0.2f degreeC" % k2c(ktemp))
            time.sleep(1)
```
这个脚本在启动ioworker之后，主进程保持每秒读取一次SMART中的温度值。ioworker会持续30秒钟，主进程会读取40秒钟温度值。用这种方式，可以实现admin命令和IO命令的并发。我们也可以在脚本中同时启动多个ioworker。
```python
    with nvme0n1.ioworker(lba_start=0, io_size=8, lba_align=64,
                          lba_random=False,
                          region_start=0, region_end=1000,
                          read_percentage=0,
                          iops=0, io_count=1000, time=0,
                          qprio=0, qdepth=9), \
        nvme0n1.ioworker(lba_start=1000, io_size=8, lba_align=64,
                         lba_random=False,
                         region_start=0, region_end=1000,
                         read_percentage=0,
                         iops=0, io_count=1000, time=0,
                         qprio=0, qdepth=9), \
        nvme0n1.ioworker(lba_start=8000, io_size=8, lba_align=64,
                         lba_random=False,
                         region_start=0, region_end=1000,
                         read_percentage=0,
                         iops=0, io_count=1000, time=0,
                         qprio=0, qdepth=9), \
        nvme0n1.ioworker(lba_start=8000, io_size=8, lba_align=64,
                         lba_random=False,
                         region_start=0, region_end=1000,
                         read_percentage=0,
                         iops=0, io_count=10, time=0,
                         qprio=0, qdepth=9):
        pass
```
或者用循环的方式创建多个ioworker：
```python
@pytest.mark.parametrize("qcount", [1, 2, 4, 8, 16])
def test_ioworker_iops_multiple_queue(nvme0n1, qcount):
    l = []
    io_total = 0
    for i in range(qcount):
        a = nvme0n1.ioworker(io_size=8, lba_align=8,
                             region_start=0, region_end=256*1024*8, # 1GB space
                             lba_random=False, qdepth=16,
                             read_percentage=100, time=10).start()
        l.append(a)

    for a in l:
        r = a.close()
        io_total += (r.io_count_read+r.io_count_write)

    logging.info("Q %d IOPS: %dK" % (qcount, io_total/10000))
```
同时创建ioworker的数量取决于NVMe设备支持的IO Qpair数量。

通过iops参数，可以控制IOWork发送IO的速度：
```python
def test_ioworker_output_io_per_second(nvme0n1, nvme0):
    nvme0.format(nvme0n1.get_lba_format(512, 0)).waitdone()

    output_io_per_second = []
    nvme0n1.ioworker(io_size=8, lba_align=16,
                     lba_random=True, qdepth=16,
                     read_percentage=0, time=7,
                     iops=1234,
                     output_io_per_second=output_io_per_second).start().close()
    logging.info(output_io_per_second)
    assert len(output_io_per_second) == 7
    assert output_io_per_second[0] != 0
    assert output_io_per_second[-1] >= 1233
    assert output_io_per_second[-1] <= 1235
```
可以看出，pynvme会精确地控制发送IO的数目。

ioworker结束之后，会通过close调用返回一个对象，包括了这些数据：

|  属性    | 类型     | 解释     | 
| ---- | ---- | ---- |
|  io_count_read    |  int    |  该ioworker一共发送的读IO数目    |    
|  io_count_write    | int     | 该ioworker一共发送的写IO数目     |   
|  mseconds    |   int   |  该ioworker工作持续的时间，单位毫秒    |    
|  latency_max_us    |   int   | 该ioworker所发送所有IO里面最大的latency时间，单位微秒     |    
|  error    |   int   |  该ioworker结束时的错误码    |    

IOWorker也可以记录并返回每秒实际发送IO的数目，以及所有IO的latency。

### Pcie
pynvme可以访问NVMe设备的PCI配置空间。首先需要获得PCIe对象：
```python
pcie = d.Pcie(nvme0)
```
类似访问Controller的BAR空间，我们通过Pcie对象的下标操作来读写PCI设备的配置空间。
```python
hex(pcie[0：4])  # Byte 0/1/2/3
```
PCIe设备的部分特性定义在配置空间的Capability中。为简化这部分操作，pynvme提供了cap_offset方法，实现Capability的定位。
```python
pm_offset = pcie.cap_offset(1)  # Power Management Capability
```
我们也可以调用reset方法实现对PCIe设备的复位。
```python
pcie.reset()
```

### subsystem
我们也可以对整个NVMe子系统做复位、掉电通知、上下电等操作。
```python
subsystem = d.Subsystem(nvme0)
subsystem.reset()
subsystem.shutdown_notify(abrupt=True)
subsystem.power_cycle(15)  # power off, delay 15 seconds, and power on
```
pynvme对NVMe设备的上下电操作是通过S3模式实现的。系统进入S3/suspend模式后，NVMe设备会被断电。在指定时间之后，系统会被唤醒，恢复对NVMe设备的供电。
关于S3模式，请参考[Suspend-to-RAM](https://01.org/linuxgraphics/gfx-docs/drm/admin-guide/pm/sleep-states.html#suspend-to-ram)。在使用此项功能之前，请现确认/sys/power/state是否包含mem，/sys/power/mem_sleep是否包含deep：
```shell
~▶ sudo cat /sys/power/state
freeze mem disk
~▶ sudo cat /sys/power/mem_sleep
s2idle [deep]
```
大部分台式机都会默认支持S3。

## pytest
为了更进一步简化脚本编写，我们使用pytest作为pynvme的测试框架。有两个好处：第一，我们只需要将注意力放在测试脚本本身。如何执行测试，执行哪些测试，如何记录log，如何记录测试结果等问题，可以由pytest解决。第二，可以利用pytest的fixture来简化测试脚本的编写。

### 定义测试函数
当执行pytest时，pytest会在当前目录或指定目录下，遍历整个目录树结构。所有文件名以test开头或者结束的文件，都是pytest的测试脚本文件。测试脚本文件里面所有以test开头或者结尾的函数，都是pytest的测试函数。我们也可以用类和方法来组织测试项目，请参考pytest文档。在pynvme中，我们建议通过目录、文件、函数这三层结构来组织所有测试项目。所有测试脚本文件都放在scripts目录及其子目录之下。driver_test.py是用来测试pynvme本身的测试文件，不建议用户直接将其用于SSD测试，毕竟测试的目的不同。测试开发工程师可以参考这里的代码来编写自己的测试脚本。

所有测试文件的开头，都需要import pytest。

### Fixtures

测试函数会带上一些预定义的参数，这些参数在pytest中称为fixture。pynvme在conftest.py里面预定义了一些fixture函数，譬如nvme0，nvm0n1等等。当pytest执行一个测试函数的时候，会先执行参数列表中指定的fixture函数，作为测试项目的初始化过程。另外，fixture也会在测试项目结束后做一些收尾动作。
```python
def test_fixture_example(nvme0, nvme0n1):
    nvme0.getfeatures(7).waitdone()
    qpair = d.Qpair(nvme0, 10)
    buf = d.Buffer(512)
    nvme0n1.read(q, buf, 0, 1).waitdone()
```
在上面的测试函数中，我们可以直接使用nvme0和nvme0n1，他们分别是pynvme预定义的Controller对象和Namespace对象。这样测试脚本的代码会显得更简洁。

### 执行测试
在执行pynvme测试之前，我们需要先初始化运行环境：
```shell
make setup
```
pynvme建议通过make test来执行测试，并在其TESTS参数中指定测试的目录、文件或者函数。
```shell
make test TESTS=scripts
make test TESTS=scripts/demo_test.py
make test TESTS=scripts/utility_test.py::test_download_firmware
```
make test会找到第一个NVMe设备的PCI地址，将其作为待测NVMe设备。对于通常的SSD测试，我们建议OS系统盘放在SATA上面，并且主板上只接一片待测NVMe设备，以免读写错误的SSD导致数据丢失。

### log

通过make test执行测试，测试过程中的log有一部分会直接显示到终端，同时也会记录更多debug信息到文件test.log。当测试出现fail，可以在test.log文件里收集详细的信息。如果需要向pynvme提交bug，请附上完整的test.log文件。

### CI

我们可以在shell的命令行环境下执行测试，指定测试的项目，在标准输出中获取测试结果，以及在test.log获取debug信息。这样我们就可以将测试整合到CI的build配置中，达到自动测试的目的。pynvme本身的测试是在GitLab CI环境中执行的。

我们也可以将固件代码的开发纳入到这个CI流程中。当固件代码仓库有新的提交出现，CI可以在shell中自动获取固件和pynvme的代码，编译固件和pynvme，用pynvme将新的固件下载到NVMe设备，做一次subsystem.power_cycle()以启用新的固件，然后就可以开始执行测试了。这样，我们可以将现代软件开发的流程和工具应用到固件开发。

## VSCode

pynvme让测试开发人员可以方便地写出简洁的测试脚本。但是pynvme还更进一步，让测试开发的过程更舒适。为此，我们推荐VSCode。如果您偏好使用Emacs，可以参考这个[配置](https://github.com/cranechu/.emacs.d/blob/master/init.el)，此处不再赘述。

### 配置

在使用VSCode之前，需要先安装VSCode，并做一些配置动作。

1. 将当前用户加入到visudo中。pynvme操作PCIe设备，很多地方需要root权限。我们通过sudo来获取权限。配过配置visudo，可以避免每次sudo时输入密码。
   ```shell
   sudo visudo
   ```
2. 安装pynvme的vscode插件。
   ```shell
   code --install-extension pynvme-console-1.0.0.vsix
   ```
3. 在.vscode/settings.json文件中，修改待测NVMe设备的PCI地址。
4. 在启动VSCode之前，需要通过make setup来初始化pynvme的运行环境。
   ```shell
   make setup; code .
   ```
![update PCI address](./pci_address.png)

### 编辑

VSCode有官方的python插件，可以在编辑python脚本的时候提供一些辅助功能，譬如代码高亮、自动补全、帮助文档等。pynvme的代码包含很多docstring文档，在编辑脚本的时候，VSCode会自动提示相关类和方法的原型和帮助文档。
![edit assistant](./docstring.png)
由于我们在测试函数的参数列表中使用了fixture，VSCode在非运行状态下无法知道这些名字的类型。所以，如果需要在编辑的时候自动获取帮助文档，可以在fixture后面加上python的类型提示。
```python
def test_fixture_with_type(nvme0n1: d.Namespace):
    nvme0n1.ioworker()
```
这样，当键盘输入到ioworker时，VSCode会自动给出ioworker方法的参数列表、默认参数值以及完整的docstring文档。

### 执行测试

首先，对于正式的测试，我们建议在命令行下面通过make test来执行，便于和CI整合。

在VSCode中，我们可以点击目录、文件、函数名右边的三角按钮来执行测试项目。通过点击“虫子”按钮进入debug模式，可以在脚本中添加断点，观察变量、对象的值。pynvme插件可以在VSCode里面显示当前的Qpair以及cmdlog。这些都能够帮助开发新的测试脚本。

![debug scripts](./debug.png)

pynvme在scripts/utility_test.py中提供了一些SSD开发和日常使用的GUI工具，譬如格式化、Sanitize、下载新固件、查看identify数据等等。这些工具也可以通过点击三角按钮来启动。
![GUI utility](./gui_utility.png)

## 总结

pynvme提供了一个Python接口的、功能完整的NVMe驱动程序，方便测试工程师开发SSD测试脚本，帮助SSD固件开发人员排查、验证问题。通过自动化的测试，将软件开发的方法、流程和工具应引入固件开发的实践中。开发团队可以同步开发固件代码和测试代码，以有效控制开发的质量和进度。
