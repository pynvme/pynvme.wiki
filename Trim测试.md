Trim操作在NVMe协议通过Dataset Management (DSM)命令来实现，是DSM命令的其中一种Attribute: Deallocation。另外，DSM命令需要构造一个range表来定义dataset。我们来看一下具体如何发起Trim操作。

```python
def test_dsm_trim(nvme0: d.Controller, nvme0n1: d.Namespace):  #L1
    trimbuf = d.Buffer(4096*2)  #L2
    q = d.Qpair(nvme0, 32)  #L3

    # DUT info
    logging.info("model number: %s" % nvme0.id_data(63, 24, str))  #L6
    logging.info("firmware revision: %s" % nvme0.id_data(71, 64, str))

    # single range
    start_lba = 0
    lba_count = 8*1024  #L11
    trimbuf.set_dsm_range(0, start_lba, lba_count)  #L12
    nvme0n1.dsm(q, trimbuf, 1, attribute=0x4).waitdone()  #L13

    # multiple range
    lba_count = lba_count//512
    for i in range(512):  #L17
        trimbuf.set_dsm_range(i, start_lba+i*lba_count, lba_count)
    nvme0n1.dsm(q, trimbuf, 512).waitdone()  #L19
```
* L1. 定义一个测试函数。这里给参数列表里面的fixture加上了type hints，这样IDE在编辑时就能知道对象的类型，从而可能给出更多文档提示。
* L2. 创建一个8K的buffer对象，用来存放range的定义。
* L3. DSM是IO命令，所以需要创建IO qpair对象。
* L6. 利用Controller.id_data()方法，获得controller identify数据中的model name和固件版本字符串。
* L11. 将要trim LBA 0-8K。
* L12. 在range中定义这一个range。
* L13. 发送DSM命令，range定义在trimbuf中，并且只有1个range。trim操作对应DSM的属性值是4。
* L17. 在此trim LBA 0-8K。但这次，我们把0-8K LBA切割成大小相同的512个range。每个小range的定义需要16字节，所以512个range的定义正好用完trimbuf的8K空间。将这些range的定义通过for循环写入trimbuf。
* L19. 发送DSM命令，range定义在trimbuf中，有512个range。DSM默认的属性值是4，也就是默认执行trim操作，所以这里可以不用传attribute参数。

下面的测试的结果。
```shell
laptop:~/pynvme▶ sudo python3 -m pytest scripts/cookbook.py::test_dsm_trim --pciaddr=3d:00.0
================================= test session starts =================================
platform linux -- Python 3.8.2, pytest-5.4.1, py-1.8.1, pluggy-0.13.1
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.8.1
collected 1 item                                                                      

scripts/cookbook.py::test_dsm_trim 
----------------------------------- live log setup ------------------------------------
[2020-05-16 09:04:56.489] INFO script(65): setup random seed: 0x84a4f798
------------------------------------ live log call ------------------------------------
[2020-05-16 09:04:56.552] INFO test_dsm_trim(164): model number: CAZ-82512-Q11 NVMe LITEON 512GB
[2020-05-16 09:04:56.552] INFO test_dsm_trim(165): firmware revision: 23201101
PASSED                                                                          [100%]
---------------------------------- live log teardown ----------------------------------
[2020-05-16 09:04:56.555] INFO script(67): test duration: 0.065 sec


================================== 1 passed in 0.13s ==================================
```