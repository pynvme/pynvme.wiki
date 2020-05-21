前面所有的测试我们都用Qpair对象来发送IO命令，简单高效。但美中不足的是固定捆绑了SQ和CQ，不能覆盖到所有测试项目。作为补充，pynvme提供了一种基于底层PCIe和Buffer类，完全绕过SPDK驱动，直接在脚本中操作NVMe设备的python space driver (psd)。基于psd，脚本可以按照任意方式来捆绑SQ/CQ，构造任意SQE、填入SQ任意地方、在任意时刻写doorbell，并从CQ中读取CQE。整个测试过程的细节完全在脚本中实现，可以对协议测试做到更好的覆盖。

```python
from psd import IOCQ, IOSQ, PRP, PRPList, SQE, CQE  #L1
def test_send_cmd_2sq_1cq(nvme0):
    cq = IOCQ(nvme0, 1, 10, PRP())  #L3
    sq1 = IOSQ(nvme0, 1, 10, PRP(), cqid=1)  #L4
    sq2 = IOSQ(nvme0, 2, 16, PRP(), cqid=1)

    cdw = SQE(8, 0, 0)  #L7
    cdw.nsid = 1  # namespace id
    cdw.cid = 222
    sq1[0] = cdw  #L10

    sqe = SQE(*cdw)  #L12
    assert sqe[1] == 1
    sqe.cid = 111
    sq2[0] = sqe  #L15
    sq2.tail = 1  #L16
    time.sleep(0.1)
    sq1.tail = 1  #L18
    time.sleep(0.1)
    
    cqe = CQE(cq[0])  #L21
    assert cqe.sct == 0
    assert cqe.sc == 0
    assert cqe.sqid == 2
    assert cqe.sqhd == 1
    assert cqe.p == 1
    assert cqe.cid == 111
    
    cqe = CQE(cq[1])  #L29
    assert cqe.sct == 0
    assert cqe.sc == 0
    assert cqe.sqid == 1
    assert cqe.sqhd == 1
    assert cqe.p == 1
    assert cqe.cid == 222

    cq.head = 2  #L37

    sq1.delete()  #L39
    sq2.delete()
    cq.delete()
```

* L1. 引入psd模块。psd是pynvme提供的一个纯脚本实现的模块，可以看作pynvme的一个外挂。pynvme具有很强的可扩展性，用户可以在外部脚本里扩展出各种功能，而不用修改pynvme内部的代码。
* L3. 建立一个IOCQ，深度为10。PRP对应一个4K大小的Buffer，用来存放队列。cqid是1。
* L4. 这里2行建立2个SQ，深度分别为10和16，sqid分别是1和2，但他们都对应到同一个CQ。这样，我们构造了一组非对称的SQ/CQ队列。
* L7. 创建一个命令cdw，SQE的初始化参数是16个dword，从dword0开始，默认值是0。这里定义了一个write zeroes命令。接着填充nsid和cid。
* L10. 将这个命令写入sq1。但这里没有写doorbell，所以设备并没有接受到这个命令。
* L12. 从刚才的命令复制另一个拷贝，nsid不变，cid换成不同的值。
* L15. 将第二条命令写入sq2。
* L16. 更新sq2的doorbell。
* L18. 等待0.1秒后更新sq1的doorbell，保证sq2里面的命令先被设备获取并执行完毕。
* L21. 从CQ中获取第一个返回的CQE字段，期望是刚才发送的第二条命令，检查各个字段。
* L29. 从CQ中获取第二个返回的CQE字段，期望是刚才发送的第一条命令，检查各个字段。
* L37. 更新CQ的doorbell。
* L39. 删除所有的SQ和CQ。

用psd来发送IO，我们可以构造任意的命令，构造任意的SQ/CQ，脚本可以控制更多的细节，作为一种补充手段来提升脚本测试的覆盖度。