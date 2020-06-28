pynvme提供了一个易用、强大的NVMe设备测试脚本开发平台，我们帮助用户开发自己的测试脚本。除此之外，我们也提供并维护了一些现成的测试脚本，其中包括了NVMe Conformance测试集。如有需要获取这个Conformance测试集，请联系我们：pynvme@gmail.com。用户将脚本拷贝或者clone到pynvme/scripts目录下，通过以下命令行执行Conformance测试。

```shell
make test TESTS=scripts/conformance
```

但是如果您还没有安装pynvme，想快速尝试一下我们的Conformance测试，那就请按照下面的步骤来创建一个USB盘上的pynvne测试环境吧。

### 制作Fedora启动盘
在Fedora Linux主页上下载并安装一个Windows工具：Fedora Media Writer。https://getfedora.org/en/workstation/download/。插入一个空白的USB盘，然后运行Fedora Media Writer。按照提示，选择Fedora 32 Workstation。Fedora Media Write会自动下载并刻录OS到USB盘。

### 启动Fedora
制作好Fedora启动盘后，我们关闭电脑。移除主板上的所有硬盘或者SSD，并只接上一块待测试的NVMe盘。然后重启电脑，并从刚才制作好的USB盘启动，进入Fedora 32的桌面环境。我们这里不用安装Fedora，只是先Try一下。

### 安装pynvme环境
1. 确认连上互联网，有线或者WIFI都可以。
2. 切换到root用户
3. 安装make
4. 安装pynvme

### 运行测试
1. 切换到pynvme目录
2. 准备pynvme运行时环境
3. 执行Conformance测试
4. 获取测试log

由于Fedora启动盘无法保持任何用户数据，所以重新启动之后需要再次安装pynvme环境才能运行测试。这里我们直接从pip获取pynvme的二进制版本，这个二进制版本可以在Fedora 32下使用。如果您需要开发pynvme和脚本，那不妨找一块SATA盘来安装Fedora并从源代码编译pynvme。https://pynvme.readthedocs.io/install.html