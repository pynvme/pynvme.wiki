发送NVMe Admin命令，需要用到Admin Queue。pynvme将Admin Queue整合到了Controller类中，所以可以直接通过Controller类的方法来发送并回收Admin命令。但是对IO命令来说，我们需要用到IO Queue（包括SQ和CQ）。为了简化测试脚本的编写，pynvme提供了Qpair类（对应于底层SPDK NVMe驱动里面的qpair）。Qpair绑定一个SQ和一个CQ，并且他们的深度是一样的。下面是一个例子。

```python
def test_create_qpairs(nvme0, nvme0n1, buf):
    qpair = d.Qpair(nvme0, 1024)
    nvme0n1.read(qpair, buf, 0)
    qpair.waitdone()
    nvme0n1.read(qpair, buf, 0, 8).waitdone()
    
    ql = []
    for i in range(15):
        ql.append(d.Qpair(nvme0, 8))

    with pytest.raises(d.QpairCreationError):
        ql.append(d.Qpair(nvme0, 8))

    nvme0n1.ioworker(io_size=8, time=1000).start().close()
        
    del qpair
    nvme0n1.ioworker(io_size=8, time=1).start().close()
```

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