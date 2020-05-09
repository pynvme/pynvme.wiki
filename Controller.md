## 脚本1

我们先来看一下Controller类。这个类提供了NVMe协议中第3章和第5章的内容，分别是对BAR空间中NVMe寄存器的访问，以及Admin命令的发送和回收。我们先来看第一个例子，获取Controller identify data里面的Serial Number (SN)。

```python
import nvme as d

if __name__ == '__main__':
    nvme0 = d.Controller(b'3d:00.0')
    id_buf = d.Buffer(4096, 'identify buffer')
    nvme0.identify(id_buf, 0, 1).waitdone()
    print("model number: %s" % id_buf[24:63])
    del id_buf
    del nvme0
```

运行这个python脚本，得到如下输出：
```shell
laptop:~/pynvme▶ sudo python3 example.py
[2020-05-09 22:05:24.051523] INFO driver.c(633) probe_cb: Attaching to NVMe Controller at 0000:3d:00.0
[2020-05-09 22:05:24.051816] INFO intr_mgt.c(174) msix_intc_init: vector_num 19
model number: b'CAZ-82512-Q11 NVMe LITEON 512GB        '
```

## 脚本2

上面这个脚本看起来已经很简单了，但pynvme提供了更进一步的简化。来看完成同样功能的第二个脚本：
```python
import pytest
import logging

import nvme as d

def test_get_model_number(nvme0):
    logging.info("model number: %s" % nvme0.id_data(63, 24, str))
```

运行这个测试文件，得到如下log：
```shell
laptop:~/pynvme▶ sudo python3 -m pytest example.py --pciaddr=3d:00.0
================================= test session starts =================================
platform linux -- Python 3.8.2, pytest-5.4.1, py-1.8.1, pluggy-0.13.1
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.8.1
collected 1 item                                                                      

example.py::test_get_model_number 
----------------------------------- live log setup ------------------------------------
[2020-05-09 22:10:23.571] INFO pciaddr(55): running tests on DUT 3d:00.0
[2020-05-09 22:10:23.588] INFO script(68): setup random seed: 0xacbfcdd3
------------------------------------ live log call ------------------------------------
[2020-05-09 22:10:23.589] INFO test_get_model_number(7): model number: CAZ-82512-Q11 NVMe LITEON 512GB
PASSED                                                                          [100%]
---------------------------------- live log teardown ----------------------------------
[2020-05-09 22:10:23.590] INFO script(70): test duration: 0.002 sec


================================== 1 passed in 0.04s ==================================
```

## 脚本3

这个脚本我们尝试发送format命令。

```python
def test_format_namespace(nvme0, nvme0n1):
    orig_timeout = nvme0.timeout
    nvme0.timeout = 100000   #100 seconds
    nvme0.format(lbaf=0, ses=1, nsid=1).waitdone()
    nvme0.timeout = orig_timeout
```

```shell
laptop:~/pynvme▶ sudo python3 -m pytest example.py::test_format_namespace --pciaddr=3d:00.0 -s
================================= test session starts =================================
platform linux -- Python 3.8.2, pytest-5.4.1, py-1.8.1, pluggy-0.13.1
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.8.1
collected 1 item                                                                      

example.py::test_format_namespace 
----------------------------------- live log setup ------------------------------------
[2020-05-09 22:27:22.147] INFO pciaddr(55): running tests on DUT 3d:00.0
[2020-05-09 22:27:22.152657] INFO driver.c(633) probe_cb: Attaching to NVMe Controller at 0000:3d:00.0
[2020-05-09 22:27:22.152990] INFO intr_mgt.c(174) msix_intc_init: vector_num 19
[2020-05-09 22:27:22.164] INFO script(68): setup random seed: 0xe9760a66
[2020-05-09 22:27:22.836307] NOTICE driver.c(1049) ns_table_init: memory is not large enough to keep CRC32 table.
[2020-05-09 22:27:22.836351] NOTICE driver.c(1050) ns_table_init: Data verification is disabled!
PASSED
---------------------------------- live log teardown ----------------------------------
[2020-05-09 22:27:31.098] INFO script(70): test duration: 8.934 sec
================================== 1 passed in 8.97s ==================================
```

[Controller API document](https://pynvme.readthedocs.io/api.html#controller)