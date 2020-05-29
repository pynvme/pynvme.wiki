前面大部分测试都是针对前端NVMe的测试，我们现在看一下如何测试FTL。我们可以利用ioworker发出特定的workload，来产生针对某个FTL特性的场景。譬如在这个测试里面，我们通过人为制造冷热数据来测试FTL里面的Static Wear Leveling特性，并观察IOPS的稳定性。

```python
def test_swl_only(nvme0: d.Controller, nvme0n1: d.Namespace, verify):
    logging.info("format")
    nvme0n1.format(512)  #L3

    io_size = 128
    ns_size = nvme0n1.id_data(7, 0)  #L6
    io_count = ns_size//io_size  # // means divide instead of comment
    logging.info("fill whole drive")
    nvme0n1.ioworker(io_size=io_size,
                     lba_random=False,
                     io_count=io_count,
                     read_percentage=0).start().close()  #L12
    
    io_per_second = []
    logging.info("write hot sequential data")
    # 10GB seq write
    nvme0n1.ioworker(io_size=8,
                     lba_random=False,
                     region_end=10*1024*1024*1024//512, #10GB
                     read_percentage=0,
                     time=10*3600,
                     output_io_per_second=io_per_second).start().close()  #L22
    logging.info(io_per_second)

    logging.info("verify whole drive")
    nvme0n1.ioworker(io_size=io_size,
                     lba_random=False,
                     io_count=io_count,
                     read_percentage=100).start().close()  #L29

    plt.plot(io_per_second)
    plt.ylim(bottom=0)
    plt.xlim(left=0)
    plt.show()
```

* L3. 开始测试之前格式化盘。
* L6. 获取盘的容量，计算IO数目，通过顺序写可以填满整个盘。
* L12. 发起ioworker，写整个盘。
* L22. 发起ioworker，写0-10GB这部分LBA空间，持续10小时。所以0-10GB存放热数据，其他LBA空间存放冷数据。理论上，冷数据占据的NAND物理块不会被释放，导致其PE次数和其他热数据占据的NAND物理块的差距会越来越大，最终触发Static Wear Leveling来搬运冷数据，从而主动释放PE次数较小的NAND物理块。
* L29. 发起ioworker，读全盘并校验数据。
* L34. 利用matplotlib输出每秒IOPS的图表。

下图是输出的每秒IOPS图表，可以观察到大概5000秒周期性的性能下降。从时间和填盘速度看，符合SWL的特点。
![SWL测试每秒IO图表](./swl_liteon.png)

这张是其中一次SWL运行时的局部放大图，可以看到SWL启动后，测试盘的IOPS性能会大幅下降。
![SWL局部放大](./liteon_swl_detail.png)

不同的盘，SWL对IOPS的影响会不一样。我们也可以用类似方法来考察SWL对latency的影响，但这类方法的FTL测试耗时较长并且不能精确控制FTL的行为。如果能搭配VU命令直接修改FTL的内部管理数据，会更快更精准地产生FTL测试场景。但VU命令由用户定义并实现，这里不展开细讲。