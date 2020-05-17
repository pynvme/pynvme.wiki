昨天我们看了第一个ioworker的例子，我们接下来会继续看很多很多ioworker的例子。除了输入参数，ioworker还有一些参数是用来获取输出数据的。在这个脚本里面，我们用output_io_per_second这个参数获取ioworker运行时间内每秒发送的IO数目。

```python
@pytest.mark.parametrize("iops", [100, 10*1000, 1000*1000])  #L1
def test_ioworker_fixed_iops(nvme0n1, iops):
    output_io_per_second = []
    nvme0n1.ioworker(io_size=8,
                     lba_random=True,
                     read_percentage=100,  #L6
                     iops=iops,  #L7
                     output_io_per_second=output_io_per_second,  #L8
                     time=10).start().close()  #L9
    logging.info(output_io_per_second)  #10
```

* L1. 参数化iops，每次测试指定不同的iops压力。
* L6. ioworker发送4K随机读IO。
* L7. 每秒发送IO的数量由参数iops指定，并且每个IO之间的间隔是均匀的。
* L8. 脚本提供一个空的List，用来接收ioworker返回的数据。
* L9. 测试持续10秒，启动后等待ioworker结束。
* L10. 打印接收到的数据。

从下面的打印数据可以看到，ioworker准确地按照指定的iops压力发送IO。在第三次测试中，指定iops大于待测设备的实际能力，这时ioworker只能尽最大可能发送IO。

```shell
laptop:~/pynvme▶ sudo python3 -m pytest scripts/cookbook.py::test_ioworker_fixed_iops --pciaddr=3d:00.0                 
================================= test session starts =================================
platform linux -- Python 3.8.2, pytest-5.4.1, py-1.8.1, pluggy-0.13.1
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.8.1
collected 3 items                                                                     

scripts/cookbook.py::test_ioworker_fixed_iops[100] 
----------------------------------- live log setup ------------------------------------
[2020-05-12 10:03:01.792] INFO pciaddr(55): running tests on DUT 3d:00.0
[2020-05-12 10:03:01.808] INFO script(68): setup random seed: 0xdd0533a2
------------------------------------ live log call ------------------------------------
[2020-05-12 10:03:15.635] INFO test_ioworker_fixed_iops(140): [100, 100, 100, 100, 100, 100, 100, 100, 100, 100]
PASSED                                                                          [ 33%]
---------------------------------- live log teardown ----------------------------------
[2020-05-12 10:03:15.637] INFO script(70): test duration: 13.829 sec

scripts/cookbook.py::test_ioworker_fixed_iops[10000] 
----------------------------------- live log setup ------------------------------------
[2020-05-12 10:03:16.343] INFO script(68): setup random seed: 0xdde2ff20
------------------------------------ live log call ------------------------------------
[2020-05-12 10:03:30.033] INFO test_ioworker_fixed_iops(140): [10000, 10000, 10000, 10000, 10000, 10000, 10000, 10000, 10000, 10000]
PASSED                                                                          [ 66%]
---------------------------------- live log teardown ----------------------------------
[2020-05-12 10:03:30.036] INFO script(70): test duration: 13.693 sec

scripts/cookbook.py::test_ioworker_fixed_iops[1000000] 
----------------------------------- live log setup ------------------------------------
[2020-05-12 10:03:30.803] INFO script(68): setup random seed: 0xdebfa281
------------------------------------ live log call ------------------------------------
[2020-05-12 10:03:44.025] INFO test_ioworker_fixed_iops(140): [357629, 359436, 359456, 359439, 359476, 359362, 359419, 359472, 359453, 359502]
PASSED                                                                          [100%]
---------------------------------- live log teardown ----------------------------------
[2020-05-12 10:03:44.027] INFO script(70): test duration: 13.225 sec


================================= 3 passed in 42.98s ==================================
```