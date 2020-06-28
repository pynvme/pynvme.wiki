pynvme提供了一个易用、强大的NVMe设备测试脚本开发平台，我们帮助用户开发自己的测试脚本。除此之外，我们也开发了很多通用的测试脚本，其中包括NVMe Conformance测试集。如有需要获取这个Conformance测试集的脚本，请发邮件至：cranechu@gmail.com。用户将脚本拷贝或者clone到pynvme/scripts目录下即可。但是如果您还没有安装pynvme，并且想快速尝试一下我们的Conformance测试，那就请按照下面的步骤来创建一个USB盘上的pynvne测试环境吧。

### 制作Fedora启动盘

在Fedora Linux主页上下载并安装Windows版本的Fedora Media Writer。https://getfedora.org/en/workstation/download/。

插入一个空白的USB盘，然后运行Fedora Media Writer。按照提示，选择Fedora 32 Workstation。Fedora Media Write会自动下载并刻录OS到USB盘。

### 启动Fedora

制作好Fedora启动盘后，我们把待测的NVMe盘接上测试主机（请移除其他硬盘和SSD），并从USB盘启动测试主机，进入Fedora 32的桌面环境。我们这里不用安装Fedora，直接在Live桌面环境下安装pynvme。

### 安装pynvme

1. 确认连上互联网。

2. 切换到root用户。
```shell
sudo su
```

3. 安装make。
```shell
dnf install make -y
```

4. 安装pynvme。
```shell
pip install pynvme
```

### 运行测试

1. 切换到pynvme目录
```shell
cd /usr/local/pynvme
```

2. 准备pynvme运行时环境
```shell
make setup
./identify_nvme
```

3. 执行Conformance测试
```shell
make test TESTS=scripts/conformance
```

4. 获取测试log
```shell
less test_*.log
```

这样我们就完成了一次Conformance测试。由于Fedora启动盘无法保持任何用户数据，所以重新启动之后需要再次安装pynvme环境才能运行测试。这里我们直接从pip获取pynvme的二进制库文件，免去了编译源代码的时间。但如果您需要开发pynvme或者测试脚本，那还是需要找一块SATA盘来安装Fedora并编译pynvme的源代码，请参考pynvme的文档。