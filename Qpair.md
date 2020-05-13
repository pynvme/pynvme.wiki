发送NVMe Admin命令，需要用到Admin Queue。pynvme将Admin Queue整合到了Controller类中，所以可以直接通过Controller类的方法来发送并回收Admin命令。但是对IO命令来说，我们需要用到IO Queue（包括SQ和CQ）。为了简化测试脚本的编写，pynvme提供了Qpair类（对应于底层SPDK NVMe驱动里面的qpair）。Qpair绑定一个SQ和一个CQ，并且他们的深度是一样的。下面是一个例子。

```python
def test_create_qpairs(nvme0, nvme0n1, buf):  #L1
    qpair = d.Qpair(nvme0, 1024)  #L2
    nvme0n1.read(qpair, buf, 0)  #L3
    qpair.waitdone(1)  #L4
    nvme0n1.read(qpair, buf, 0, 8).waitdone()  #L5
    
    ql = []
    for i in range(15):  #L8
        ql.append(d.Qpair(nvme0, 8))

    with pytest.raises(d.QpairCreationError):
        ql.append(d.Qpair(nvme0, 8))  #L12

    nvme0n1.ioworker(io_size=8, time=1000).start().close()  #L14
        
    del qpair  #L16
    nvme0n1.ioworker(io_size=8, time=1).start().close()  #L17
```
* L1. 创建一个测试函数，声明Controller和Namespace。同时获取一个Buffer对象，默认大小为4K。
* L2. 建立Qpair对象，pynvme支持的最大深度是1024。
* L3. 发出IO命令read，操作在nvme0n1这个Namespace上，并通过刚才创建的qpair对象发送。
* L4. 等待qpair上面的命令回收。
* L5. 也可以用这种写法来完成IO命令的发送和回收。
* L8. 待测设备支持16个IO queue，所以我们可以再创建15个qpair。加上L2创建的qpair，一共创建了16个qpair。
* L12. 尝试再多创建一个qpair，期望会产生异常。第11行是pytest中捕获异常的方法。
* L14. 创建一个ioworker。ioworker会创建并独占一个qpair。此时设备没有更多qpair可用，因此这里创建ioworker也会失败。
* L16. 删除L2创建的qpair。
* L17. 这时设备释放了一个qpair，ioworker可以被正常创建了。

下面是该测试产生的log，可以看到L14处创建的ioworker产生了一个Warning（pytest可以捕获Warning，但我们这里特意没有这么做）。这个脚本里面需要注意的是，我们用一个List来保持所有创建的Qpair，避免被Python自动释放。Qpair的SQ/CQ是对称的，后续文章我们会给出非对称SQ/CQ的测试方法。

```shell
laptop:~/pynvme▶ sudo python3 -m pytest scripts/cookbook.py::test_create_qpairs --pciaddr=3d:00.0
================================= test session starts =================================
platform linux -- Python 3.8.2, pytest-5.4.1, py-1.8.1, pluggy-0.13.1
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.8.1
collected 1 item                                                                      

scripts/cookbook.py::test_create_qpairs 
----------------------------------- live log setup ------------------------------------
[2020-05-11 09:09:11.671] INFO pciaddr(55): running tests on DUT 3d:00.0
[2020-05-11 09:09:11.688] INFO script(68): setup random seed: 0xfea61d1c
PASSED                                                                          [100%]
---------------------------------- live log teardown ----------------------------------
[2020-05-11 09:09:16.024] INFO script(70): test duration: 4.336 sec


================================== warnings summary ===================================
scripts/cookbook.py::test_create_qpairs
  /home/cranechu/pynvme/scripts/cookbook.py:58: UserWarning: ioworker host ERROR -1
    nvme0n1.ioworker(io_size=8, time=1000).start().close()

-- Docs: https://docs.pytest.org/en/latest/warnings.html
============================ 1 passed, 1 warning in 4.38s =============================
```