发送一个IO命令，需要Buffer，Qpair，Namespace。我们已经看过前面两个类，现在轮到Namespace了。通过Namepsace类，脚本可以向某个Namespace发出IO命令，当然也可以同时向多个Namespace发送任意IO命令。Namespace类主要提供NVMe协议里面第6章内容的支持。这里是一个例子。

```python
def test_namespace_multiple(buf):  #L1
    addr_list = [b'3d:00.0']  #L2
    nvme_list = [d.Controller(a) for a in addr_list]  #L3

    for nvmex in nvme_list:  #L5
        qpair = d.Qpair(nvmex, 8)  #L6
        nvmexn1 = d.Namespace(nvmex)  #L7

        #Check if support write uncorrectable command
        wuecc_support = nvmex.id_data(521, 520) & 0x2
        if wuecc_support != 0:  #L11
            nvmexn1.write_uncorrectable(qpair, 0, 8).waitdone()  #L12
            with pytest.warns(UserWarning, match="ERROR status: 02/81"):
                nvmexn1.read(qpair, buf, 0, 8).waitdone()  #L14
            nvmexn1.write(qpair, buf, 0, 8).waitdone()  #L15
            nvmexn1.read(qpair, buf, 0, 8).waitdone()  #L16
```
* L1. 建立一个测试函数，声明一个4K的Buffer对象。
* L2. 将所有待测设备的BDF地址收集在一个List里面，这里受限于平台，只有一个设备。可以加入更多。
* L3. 对所有提供的BDF地址实例化Controller对象。
* L5. 对所有Controller对象依次做下列测试。当然也可以使用Python的mutliprocessing的多进程实现并发测试。
* L6. 在被测controller上建立qpair对象。
* L7. 在被测controller上建立namespace对象。
* L11. 检查这个controller是否支持write uncorrectable命令。
* L12. 发出write uncorrectable命令，将LBA0-7定义为uncorrectable。
* L14. 读取LBA0-7，期望能产生02/81（Unrecovered Read Error）错误状态，并捕获这个warning。
* L15. 写LBA0-7，覆盖掉uncorrectable状态。
* L16. 再次读取LBA0-7，能正常读取，没有错误状态。

以前pytest命令行里面会带上pciaddr参数。这个参数给给pytest fixture nvme0使用的。但这个测试函数定义里面并没有用到nvme0，所以不需要代码pciaddr这个参数。参数-s会让pytest打印更多log到屏幕。我们能看到第一次读返回了02/81的错误状态，而且这个错误状态被脚本捕获，符合脚本的期望，所以最终测试结果是PASS。

```shell
laptop:~/pynvme▶ sudo python3 -m pytest scripts/cookbook.py::test_namespace_multiple -s
================================= test session starts =================================
platform linux -- Python 3.8.2, pytest-5.4.1, py-1.8.1, pluggy-0.13.1
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.8.1
collected 1 item                                                                      

scripts/cookbook.py::test_namespace_multiple 
----------------------------------- live log setup ------------------------------------
[2020-05-11 11:29:13.810] INFO script(68): setup random seed: 0xf3745144
[2020-05-11 11:29:13.816045] INFO driver.c(633) probe_cb: Attaching to NVMe Controller at 0000:3d:00.0
[2020-05-11 11:29:13.816804] INFO intr_mgt.c(174) msix_intc_init: vector_num 19
[2020-05-11 11:29:14.662563] NOTICE nvme_qpair.c(132) nvme_io_qpair_print_command: READ sqid:1 cid:5 nsid:1 lba:0 len:8
[2020-05-11 11:29:14.662602] NOTICE nvme_qpair.c(303) spdk_nvme_qpair_print_completion: UNRECOVERED READ ERROR (02/81) sqid:1 cid:5 cdw0:0 sqhd:0002 p:1 m:0 dnr:1
PASSED
---------------------------------- live log teardown ----------------------------------
[2020-05-11 11:29:15.400] INFO script(70): test duration: 1.590 sec


================================== 1 passed in 1.62s ==================================
```