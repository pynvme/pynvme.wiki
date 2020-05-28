在JEDEC耐久性测试中，client产品的测试是通过回放一段预先录制的IO序列来实现的，JEDEC称之为master trace。pynvme可以回放这个master trace。pynvme同时也提供了自己的IO序列记录和回放工具，解决了JEDEC trace的一些局限：
1. 只支持read, write, trim命令。pynvme支持更多类型的IO命令。
2. trim命令只能附带1个range。pynvme支持记录trim命令的完整的range列表。
2. 没有timestamp。pynvme记录IO时会带上时间信息，并按照这个时间来回放IO。
3. 只有1个queue，属于SATA时代的trace。pynvme支持多个IO queue的记录和回放。
4. 不提供抓取trace的工具。pynvme基于QEMU的虚拟NVMe设备，提供开源的IO序列记录工具，用户可以自行抓取任意OS和应用软件的IO序列。

下图是IO序列记录和回放的基本概念：
![流程](./trace.png)

pynvme在完成IO序列的记录后，会生成一个IO序列的图表。X轴是时间，Y轴是LBA空间。绿色是读IO，红色是写IO。从这个图表能直观地看出IO序列的大致行为。如下图所示，是Crystal Disk Mark在Windows 10上运行的IO序列。IO序列的记录文件是一个压缩文件。
![记录](./record.png)

pynvme提供了工具来回放IO序列的记录文件。在回放IO序列后，pynvme会产生一个延迟时间的统计图表。X轴是延迟时间，Y轴是IO个数。X和Y都是log轴。如下图是一次回放IO后产生的延迟统计。可以看到大部分IO都在1ms之内完成，但是也有一部分长尾IO的延迟长达400ms之久。
![回放](./replay.png)

回放IO序列的工具是通过ioworker实现的。下面这个脚本演示了相关参数的使用方法。

```python
def test_ioworker_io_sequence_read_write_trim_flush_uncorr(nvme0n1):
    cmd_seq = [(000000, 1, 0, 8),  #L2
               (200000, 2, 3, 1),
               (400000, 1, 2, 1),
               (600000, 9, 1, 1),
               (800000, 4, 0, 8),
               (1000000, 0, 0, 0)]
    cmdlog_list = [None]*len(cmd_seq)  #L8

    r = nvme0n1.ioworker(io_sequence=cmd_seq,  #L10
                         output_cmdlog_list=cmdlog_list).start().close()

    assert r.mseconds > 1000  #L13
    assert cmdlog_list[-1][2] == 0  #L14
    assert cmdlog_list[-2][2] == 4
    assert cmdlog_list[-3][2] == 9
    assert cmdlog_list[-4][2] == 1
    assert cmdlog_list[-5][2] == 2
    assert cmdlog_list[-6][2] == 1
```
* L2. 定义一个IO序列。每一行有4个数据，分别是时间戳（micro-second）、命令操作符、起始LBA、LBA个数。
* L8. 定义一个记录命令的List，用来记录ioworker回放IO序列时产生的命令。按照命令返回的时间排序。
* L10. 发起ioworker来回放IO，并且返回cmdlog。
* L13. 确认ioworker运行的时间是否大于IO序列的最长时间。
* L14. 检查实际完成的IO的命令操作符是否和定义的IO序列一致。
