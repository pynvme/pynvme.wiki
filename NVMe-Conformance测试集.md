pynvme提供了一个易用、强大的NVMe设备测试脚本开发平台，我们帮助用户开发自己的测试脚本。除此之外，我们也开发了很多通用的测试脚本让客户直接使用，其中包括NVMe Conformance测试集。如有需要获取这个Conformance测试集的脚本，请发邮件至：cranechu@gmail.com。用户将脚本拷贝或者clone到pynvme/scripts目录下即可。目前我们提供如下测试文件：
```shell
laptop:~/pynvme/scripts/conformance▶ tree
.
├── 01_admin_cmd
│   ├── abort_test.py
│   ├── aer_test.py
│   ├── dst_test.py
│   ├── features_test.py
│   ├── firmware_test.py
│   ├── format_test.py
│   ├── identify_test.py
│   ├── logpage_test.py
│   ├── mi_test.py
│   ├── queue_test.py
│   └── sanitize_test.py
├── 02_nvm_cmd
│   ├── compare_test.py
│   ├── deallocate_test.py
│   ├── flush_test.py
│   ├── read_test.py
│   ├── verify_test.py
│   ├── write_test.py
│   ├── write_uncorrectable_test.py
│   └── write_zeroes_test.py
├── 03_features
│   ├── power_management_test.py
│   ├── reset_test.py
│   └── write_protect_test.py
├── 04_registers
│   ├── controller_test.py
│   ├── pcie_test.py
│   └── power_test.py
├── 05_controller
│   ├── arbitration_test.py
│   ├── interrupt_test.py
│   ├── prp_test.py
│   ├── sq_cq_test.py
│   └── sqe_cqe_test.py
└── 06_tcg
```

但是如果您还没有安装pynvme，并且想快速尝试一下我们的Conformance测试，那就请按照下面的步骤来创建一个USB盘上的pynvne测试环境吧。

### 制作Fedora启动盘

在Fedora Linux主页上下载并安装Windows版本的Fedora Media Writer。https://getfedora.org/en/workstation/download/
![install fedora](0_install_fedora.png)
插入一个空白的USB盘，然后运行Fedora Media Writer。按照提示，选择Fedora Workstation 32。Fedora Media Write会自动下载并刻录OS到USB盘。

### 启动Fedora

制作好Fedora启动盘后，我们把待测的NVMe盘接上测试主机（请移除其他硬盘和SSD），并从USB盘启动测试主机，进入Fedora 32的桌面环境。我们这里不用安装Fedora，点Try Fedora。
![try fedora](1_try_fedora.png)

### 安装pynvme

1. 确认连上互联网，可以选择WIFI热点。
![connect network](2_connect_network.PNG)

2. 按Window键，输入`terminal`，回车打开命令行终端。
![open terminal](3_open_terminal.PNG)

3. 切换到root用户，安装make和pynvme。
```shell
sudo su
dnf install make -y
pip install pynvme
```
![install pynvme](4_install_pynvme.png)

### 运行测试

1. 安装pynvme完成之后，我们先切换到pynvme目录。依然需要使用root用户来运行测试。
```shell
sudo su
cd /usr/local/pynvme
```

2. 准备pynvme运行时环境，并运行`identify_nvme`。
```shell
make setup
./identify_nvme
```

3. 如果上面的`identify_nvme`能找到正确的NVMe待测设备，那我们就可以执行Conformance测试了。
```shell
make test TESTS=./scripts/conformance
```
![test conformance](5_test_conformance.JPG)

4. 测试结束后，可以获取测试的log文件。
```shell
less test_*.log
```

这样我们就完成了一次Conformance测试。由于Fedora启动盘无法保持任何用户数据，所以重新启动之后需要再次安装pynvme环境才能运行测试。这里我们直接从pip获取pynvme的二进制库文件，省去了编译源代码的时间。但如果您需要开发pynvme或者测试脚本，那还是需要找一块SATA盘来安装Fedora并编译pynvme的源代码，请参考pynvme的文档：https://pynvme.readthedocs.io/install.html 。
