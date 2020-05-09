欢迎大家来了解和使用pynvme。我们在接下来的21天时间里带大家一起学习如何使用pynvme，主要是如何通过pynvme开发测试脚本。在开始这21天pynvme之旅之前，让我们先做些准备工作。

## 为什么开发pynvme，为谁开发？

基于这些原因，很多厂家会选择ULink的DriveMaster。但其专有的脚本语法和封闭的工具，以及加密的测试脚本，使得其采购成本、开发成本和执行成本都非常高，甚至是痛苦的。IoL所使用的内核态的dNVMe驱动在性能方面也无法满足要求。

## pynvme

2015年Intel开源了SPDK，为数据中心存储提供一系列软件支持，其中包括了NVMe驱动。SPDK的整体架构非常清晰，NVMe驱动模块的接口完整，实现了大部分NVMe设备的功能。SPDK也经过数据中心的实践检验，有稳定性的保障。但另一方面，SPDK毕竟是以数据中心存储系统为设计目标，会缺少一些SSD测试所需要的功能，譬如：

1. SPDK采用轮询，不支持中断；
2. SPDK只提供C语言的接口，直接在SPDK上面开发测试程序的成本高，并且容易引入bug；
3. 没有提供cmdlog等专门用于测试和调试的功能，测试过程中遇到问题不容易分析；
4. NVMe的SQ和CQ被绑定为1:1的Qpair；
5. 只支持NVMe协议。

![SPDK Architecture](./spdk.jpg)

但是作为一个Intel的开源项目，SPDK的文档和代码非常规范，模块之间高度解耦。我们以SPDK的NVMe驱动为起点，开发了NVMe设备的测试驱动。这就是pynvme的缘起。

在SPDK的基础上，我们在pynvme中实现了这些功能：

1. 支持MSIx中断：通过软件实现的中断控制器，提供中断相关的测试接口；
2. 通过Cython的封装，为SPDK的NVMe驱动提供了Python接口，抽象出controller, namespace, qpair, buffer, ioworker等对象和方法；
3. 实现了cmdlog：将NVMe测试驱动最近发送的若干条NVMe command及其completion结构记录到cmdlog中；
4. 提供通用化的命令接口，可以发送任何NVMe command，包括VS command，甚至是不符合NVMe协议要求的命令；
5. 结合pytest及其fixture，进一步简化测试脚本的开发和执行；
6. 通过vscode及其插件，在IDE中开发和调试测试脚本，并能查看测试过程中寄存器、Qpair以及cmdlog的数据；
7. 通过S3/standby模式实现SSD设备的电源控制，无需任何额外设备就可以在普通PC上实现部分上下电测试；
9. 实现ioworker，以多进程的方式对同一个SSD设备进行并发读写操作，加大测试压力；
10. 自动计算、记录、校验每个LBA的CRC，实现数据完整性的测试；
11. 自动在每个LBA数据中插入LBA地址等信息，以发现其他数据一致性问题；
12. 可以读写PCI配置空间，以及BAR空间。

pynvme实现了众多NVMe SSD测试所需的功能，并通过Python提供一致的脚本接口。就像美味的煎饼果子，用煎饼包裹各种不同的食材，呈现统一而诱人的风味。pynvme就是专为NVMe SSD测试而生的煎饼大侠！:)

![pynvme logo](./logo.jpg)

在pynvme中，我们保留了SQ/CQ的Qpair模型，因为这符合实际的使用方式。另外，我们也没有考虑对SATA协议的支持。在整个pynvme开发过程中，我们同步实现对NVMe测试驱动的测试，并在GitLab的CI环境中做到持续测试，以保证pynvme测试驱动的质量。pynvme是一个独立的开源项目，不同的团队可以使用这个测试驱动和框架，甚至共享一部分测试脚本，以提高测试的自动化程度，加快开发的迭代节奏。

## 设计

![pynvme架构图](./pynvme.png)

如上图所示，pynvme在SPDK NVMe驱动的基础上，扩充了一些测试相关的功能，并对外提供Python API接口。

## 硬件环境的准备


## 软件环境的准备


## 安装

pynvme在Linux上通过编译源代码安装，推荐使用Fedora 30。首先下载源代码：
```shell
git clone https://github.com/pynvme/pynvme
```
然后编译：
```shell
cd pynvme
./install.sh
```
最终能得到类似*nvme.cpython-37m-x86_64-linux-gnu.so*的二进制库文件，我们称之为nvme驱动库。我们在Python脚本中可以通过import来引入pynvme的驱动库：
```python
import nvme as d
```

## 安装和验证

