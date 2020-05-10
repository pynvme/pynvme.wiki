我们先来看一下Controller类。这个类提供了对NVMe协议中第3章和第5章内容的支持，分别是访问BAR空间中的NVMe寄存器，以及发送和回收Admin命令。Controller类的完整文档在[这里](https://pynvme.readthedocs.io/api.html#controller)。

在这个例子里面，我们测试了Sanitize操作。

```python
import time
import pytest  #L2
import logging

import nvme as d  #L5


def test_sanitize_operations_basic(nvme0, nvme0n1):  #L8
    if nvme0.id_data(331, 328) == 0:  #L9
        pytest.skip("sanitize operation is not supported")  #L10

    logging.info("supported sanitize operation: %d" % nvme0.id_data(331, 328))
    nvme0.sanitize().waitdone()  #L13

    # check sanitize status in log page
    buf = d.Buffer(4096)  #L16
    nvme0.getlogpage(0x81, buf, 20).waitdone()  #L17
    while buf.data(3, 2) & 0x7 != 1:  #L18
        time.sleep(1)
        nvme0.getlogpage(0x81, buf, 20).waitdone()  #L20
        progress = buf.data(1, 0)*100//0xffff
        logging.info("%d%%" % progress)
```

* L2. 引入python模块：time, pytest, logging。我们尽可能使用Python社区现成的成熟的模块，特别是其中的pytest模块。在运行pytest时，pytest会把这个Python文件作为一个测试文件，执行里面所有的测试项目。
* L5. 引入pynvme模块。
* L8. 定义了一个标准的Python函数。函数名以test_开头，这样pytest在运行时，会把这个函数作为一个测试项目。pytest会把函数的参数作为一个fixture，实现测试对象的初始化和回收。这里我们声明名字nvme0，pytest在conftest.py文件里面会找到nvme0的定义。fixture替代了传统测试框架的初始化和回收的过程，更加灵活。具体可以参考[pytest文档](https://docs.pytest.org/en/latest/fixture.html)。
* L9. 提取controller identify data的字段328-331字节，看是否支持sanitize操作。
* L10. 如果不支持sanitize，跳过这个测试项目。
* L13. 发起sanitize操作。发出的sanitize命令会立刻返回，但sanitize操作是后台操作，需要通过getlogpage检查状态。
* L16. 创建一个大小为4096字节的Buffer对象buf。Buffer的内存是物理连续的，所以可以作为NVMe命令的DMA空间。pynvme底层驱动会自动为Buffer生成PRP，填充到命令里面。
* L17. 发送getlogpage admin命令获取Sanitize Status，并等待命令结束。
* L18. 检查sanitize status，如果没有结束则进入循环。
* L20. 获取Sanitize Status的logpage数据，提取字段Sanitize Progress，并输出到log。

我们的测试脚本通过pytest来运行，可以指定测试文件和函数的名字，在pciaddr参数中提供待测设备的BDF地址。具体命令行和输出如下。
```shell
laptop:~/pynvme▶ sudo python3 -m pytest scripts/sanitize_test.py::test_sanitize_operations_basic --pciaddr=3d:00.0 -s
================================= test session starts =================================
platform linux -- Python 3.8.2, pytest-5.4.1, py-1.8.1, pluggy-0.13.1
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.8.1
collected 1 item                                                                      

scripts/sanitize_test.py::test_sanitize_operations_basic 
----------------------------------- live log setup ------------------------------------
[2020-05-10 16:03:21.050] INFO pciaddr(55): running tests on DUT 3d:00.0
[2020-05-10 16:03:21.059660] INFO driver.c(633) probe_cb: Attaching to NVMe Controller at 0000:3d:00.0
[2020-05-10 16:03:21.060091] INFO intr_mgt.c(174) msix_intc_init: vector_num 19
[2020-05-10 16:03:21.076] INFO script(68): setup random seed: 0xa9f24d0c
[2020-05-10 16:03:21.802312] NOTICE driver.c(1049) ns_table_init: memory is not large enough to keep CRC32 table.
[2020-05-10 16:03:21.802351] NOTICE driver.c(1050) ns_table_init: Data verification is disabled!
------------------------------------ live log call ------------------------------------
[2020-05-10 16:03:21.803] INFO test_sanitize_operations_basic(12): supported sanitize operation: 2
[2020-05-10 16:03:22.812] INFO test_sanitize_operations_basic(22): 1%
[2020-05-10 16:03:23.814] INFO test_sanitize_operations_basic(22): 3%
[2020-05-10 16:03:24.816] INFO test_sanitize_operations_basic(22): 5%
[2020-05-10 16:03:25.818] INFO test_sanitize_operations_basic(22): 7%
[2020-05-10 16:03:26.819] INFO test_sanitize_operations_basic(22): 9%
[2020-05-10 16:03:27.820] WARNING test_sanitize_operations_basic(20): AER triggered, dword0: 0x810106
[2020-05-10 16:03:27.821] INFO test_sanitize_operations_basic(22): 100%
PASSED
---------------------------------- live log teardown ----------------------------------
[2020-05-10 16:03:27.822] INFO script(70): test duration: 6.747 sec


================================== warnings summary ===================================
scripts/sanitize_test.py::test_sanitize_operations_basic
  /home/cranechu/pynvme/scripts/sanitize_test.py:20: UserWarning: AER notification is triggered
    nvme0.getlogpage(0x81, buf, 20).waitdone()

-- Docs: https://docs.pytest.org/en/latest/warnings.html
============================ 1 passed, 1 warning in 6.81s =============================
```
