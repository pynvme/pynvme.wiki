ioworker是Namespace类的一个方法，它提供了大量参数，让脚本产生各种IO工作压力，并获取统计数据。ioworker有点类似于fio，但有几个不同的地方。首先，ioworker提供原生的python接口，方便脚本调用；其次，ioworker的性能更高，性能结果更稳定。接下来的很多例子都会出现ioworker，我们先看一个用ioworker测试iops性能的例子。

```python
@pytest.mark.parametrize("qcount", [1, 1, 2, 4])  #L1
def test_ioworker_iops_multiple_queue(nvme0n1, qcount):
    l = []
    io_total = 0
    for i in range(qcount):  #L5
        a = nvme0n1.ioworker(io_size=8,   #L6
                             lba_align=8,  #L7
                             region_start=0,
                             region_end=256*1024*8,  #L9
                             lba_random=False,   #L10
                             qdepth=16,  #L11
                             read_percentage=100,   #L12
                             time=10).start()  #L13
        l.append(a)  #L14

    for a in l:  #L16
        r = a.close()
        io_total += r.io_count_read

    logging.info("Q %d IOPS: %.3fK" % (qcount, io_total/10000))  #20
```
* L1. 利用pytest参数化的特性，这个测试函数会被自动执行4次，每次qcount参数从附带的List中获取。
* L5. 在一次测试中，重复创建指定数目的ioworker，每个ioworker都是一个独立的进程，并独占一个qpair。
* L6. 每个ioworker都有很多参数可以设置，具体可以参考pynvme的在线文档。这里定义每个IO的大小为8个LBA（和空间相关的参数都是以LBA为单位的1base数值）。另外，每个ioworker都是运行在某个Namespace上的，脚本可以同时启动工作在不同Namespace上面的多个ioworker。
* L7. 每个IO对齐在8个LBA的位置上。
* L9. 将IO限定于LBA[0, 256*1024*8)之间，也就是前面1GB字节的空间。
* L10. 顺序IO。
* L11. qpair深度为16。
* L12. 百分百的读IO。
* L13. ioworker持续工作10秒钟。定义好ioworker之后，通过start()方法启动ioworker。
* L14. 将启动后的ioworker记录在List l中。
* L16. 等待List l中所有ioworker工作结束，并累计每个ioworker返回的读IO的数目。
* L20. 计算并记录总的IOPS数值。

ioworker的大部分参数都有一个合理的默认值，所以调用ioworker的脚本并不总是非常冗长。上面的脚本测试结果如下。可以看到测试被重复了4次，每次qcount按照给定参数来配置，而且pynvme会自动给每次测试一个不同的随机数种子（脚本也可以自己设置随机数种子）。其中qcount为1的测试重复了2次，他们的测试结果一致性是非常高的。

```shell
laptop:~/pynvme▶ sudo python3 -m pytest scripts/cookbook.py::test_ioworker_iops_multiple_queue --pciaddr=3d:00.0
================================= test session starts =================================
platform linux -- Python 3.8.2, pytest-5.4.1, py-1.8.1, pluggy-0.13.1
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.8.1
collected 4 items                                                                     

scripts/cookbook.py::test_ioworker_iops_multiple_queue[10] 
----------------------------------- live log setup ------------------------------------
[2020-05-12 09:04:46.537] INFO pciaddr(55): running tests on DUT 3d:00.0
[2020-05-12 09:04:46.553] INFO script(68): setup random seed: 0xcafd8b0
------------------------------------ live log call ------------------------------------
[2020-05-12 09:05:00.029] INFO test_ioworker_iops_multiple_queue(128): Q 1 IOPS: 342.432K
PASSED                                                                          [ 25%]
---------------------------------- live log teardown ----------------------------------
[2020-05-12 09:05:00.031] INFO script(70): test duration: 13.479 sec

scripts/cookbook.py::test_ioworker_iops_multiple_queue[11] 
----------------------------------- live log setup ------------------------------------
[2020-05-12 09:05:00.757] INFO script(68): setup random seed: 0xd88977a
------------------------------------ live log call ------------------------------------
[2020-05-12 09:05:14.025] INFO test_ioworker_iops_multiple_queue(128): Q 1 IOPS: 342.475K
PASSED                                                                          [ 50%]
---------------------------------- live log teardown ----------------------------------
[2020-05-12 09:05:14.027] INFO script(70): test duration: 13.269 sec

scripts/cookbook.py::test_ioworker_iops_multiple_queue[2] 
----------------------------------- live log setup ------------------------------------
[2020-05-12 09:05:14.749] INFO script(68): setup random seed: 0xe5e161e
------------------------------------ live log call ------------------------------------
[2020-05-12 09:05:28.031] INFO test_ioworker_iops_multiple_queue(128): Q 2 IOPS: 357.238K
PASSED                                                                          [ 75%]
---------------------------------- live log teardown ----------------------------------
[2020-05-12 09:05:28.033] INFO script(70): test duration: 13.284 sec

scripts/cookbook.py::test_ioworker_iops_multiple_queue[4] 
----------------------------------- live log setup ------------------------------------
[2020-05-12 09:05:28.754] INFO script(68): setup random seed: 0xf33c7ba
------------------------------------ live log call ------------------------------------
[2020-05-12 09:05:43.073] INFO test_ioworker_iops_multiple_queue(128): Q 4 IOPS: 359.597K
PASSED                                                                          [100%]
---------------------------------- live log teardown ----------------------------------
[2020-05-12 09:05:43.075] INFO script(70): test duration: 14.322 sec


================================= 4 passed in 57.29s ==================================
```