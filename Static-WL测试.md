前面大部分测试都是针对前端NVMe的功能。我们可以通过pynvme发出特定的IO workload，来制造某种针对FTL设计的测试。譬如这个测试里面，我们通过冷热数据来测试FTL里面的Static Wear Leveling特性，并观察IOPS的稳定性。

```python
def test_static_wear_leveling(nvme0: d.Controller, nvme0n1: d.Namespace, verify):
    logging.info("format")
    nvme0n1.format(512)  #L3

    io_size = 128
    ns_size = nvme0n1.id_data(7, 0)  #L6
    io_count = ns_size//io_size
    logging.info("fill whole drive")
    nvme0n1.ioworker(io_size=io_size,
                     lba_random=False,
                     io_count=io_count,  #L11
                     read_percentage=0).start().close()
    
    distribution = [0]*100
    for i in [0, 3, 11, 28, 60, 71, 73, 88, 92, 98]:  #L15
        distribution[i] = 1000
    io_per_second = []
    logging.info("write hot data")
    nvme0n1.ioworker(io_size=8,
                     lba_random=True,
                     distribution = distribution,  #L21
                     read_percentage=0,
                     time=10*3600,
                     output_io_per_second=io_per_second).start().close()
    logging.info(io_per_second)  #L25

    logging.info("verify whole drive")
    nvme0n1.ioworker(io_size=io_size,
                     lba_random=False,
                     io_count=io_count,
                     read_percentage=100).start().close()   #L31
```

* L3. 开始测试之前格式化盘。
* L6. 获取盘的容量，计算IO数目，通过顺序写可以填满整个盘。
* L11. 发起ioworker，填盘。
* L15. 全盘分为100个子区间，其中10个子区间为热数据，持续在上面写数据。
* L21. 发起这个ioworker，持续写热数据，理论上会导致Static Wear Leveling触发搬运冷数据。
* L25. 打印整个过程的IOPS，也可以通过matplotlib画图。
* L31. 读整个盘，因为声明了verify参数，所以也会校验整个盘的数据。

下图是每秒IO的图表，可以观察到大概6000秒的周期性性能下降。从时间和填盘速度可以推断SWL被触发了。后面性能下降越来越频繁，则有可能是SWL没有做好冷热数据分离导致的。
![SWL测试每秒IO图表](./swl_only.png)