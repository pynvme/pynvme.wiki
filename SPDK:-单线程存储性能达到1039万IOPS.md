Translated from https://spdk.io/news/2019/05/06/nvme/

2019年5月6日 • Ben Walker和Jim Harris

是的，你没有看错。就是1039万 IOPS，单线程4K随机读操作。不信？这篇文章会好好讲一讲我们是什么做到的。

***

# 介绍

刚接触SPDK的人需要知道，SPDK是运行在用户态的一组C函数库，她重新定义了块存储设备的系统软件栈。SPDK包含了很多你能在传统OS的存储系统软件中找到的功能，从设备驱动一路向上到逻辑卷管理。SPDK是针对我们所说的下一代存储介质而重新设计的，譬如Intel的Optane设备。因此，低延时和高吞吐量是这个项目设计的主要考虑。SPDK有许多[文档](https://spdk.io/doc)可供参考，特别是[介绍](https://spdk.io/doc/intro.html)和[概念](https://spdk.io/doc/concepts.html)部分。

下面我们介绍SPDK实现如此夸张性能所采用的技术和策略。我们这个系列会从最底层的用户态NVMe驱动开始。我们先展示一些基准测试，SPDK在可以买到的硬件设备之上仅用一个线程就能执行超过每秒1000万个4K随机读IO。这个系列的后续文章会探索SPDK存储系统软件栈的上层部分的性能，包括通用的块设备API，逻辑卷，直至网络上的NVMe-oF或使用vhost的虚拟机。

这是一篇非常技术性的文章（希望如此）。我们会讨论非常底层的硬件概念：CPU缓存，PCIe，MMIO，Direct I/O等等，以及这些硬件如何驱动我们的软件设计。所以，泡一杯咖啡，静下心来慢慢看吧。

# 大数字

让我们先展示一下这个测试的数据：
![](https://spdk.io/img/blog/big_numbers_4k.png)  
4K随机读，每个设备的队列深度是128。

|配置 |    |
|-----|----|
|CPU |英特尔®至强® Platinum 8280L CPU @ 2.70GHz|
|内存|12x 16GB 2667MHz DDR4|
|存储|21 x Intel® SSD DC P4600 1.6TB|
|平台|英特尔® 服务器主板 S2600WFT|
|BIOS|SE5C620.86B.0D.01.0250.112320180145|
|OS|Linux Fedora29 5.0.0-rc6 +|
|超线程|ON|
|Turbo|ON|
|Turbo频率|4.0 GHz|

这个就是我们所要展示的数据，单线程4K随机读1039万IOPS。测试平台的硬件虽然比你们家用游戏电脑要贵得多，但确实是商用的能买得到的设备。只是常规的英特尔®至强®服务器平台，加上了一堆NVMe SSD。

我们也顺便测试了512字节随机读性能，使用了20块英特尔® Optane™ SSD DC P4800X。
![](https://spdk.io/img/blog/big_numbers.png)  
512字节随机读，每个设备的取队列深度为32。

这第二个基准测试最惊人的地方是：每个IO的平均延迟只有57us。

|配置 |    |
|-----|----|
|CPU |英特尔®至强® Platinum 8280L CPU @ 2.70GHz|
|内存|12x 16GB 2667MHz DDR4|
|存储|20 x 英特尔®Optane™SSD DC P4800X 375GB|
|平台|英特尔® 服务器主板 S2600WFT|
|BIOS|SE5C620.86B.0D.01.0250.112320180145|
|OS|Linux Fedora29 5.0.0-rc6 +|
|超线程|ON|
|Turbo|ON|
|Turbo频率|4.0 GHz|

# 我们是如何做到的？

好，现在是真正有趣的地方了！我们开始深入讲解SPDK能达到如此高性能的每一个环节。如果你还不是很清楚如何给NVMe设备发送IO，请先阅读：[向NVMe设备发送IO](https://spdk.io/doc/nvme_spec.html)。

我们先定一个能达到的小目标，比方说我先10秒发他1个亿的IO。我们的测试使用了Intel®Xeon® Platinum 8280L (Cascade Lake)处理器，Turbo频率可以达到4.0GHz。这意味着我们只有400个时钟周期（100ns）来处理一个IO。CPU资源显然非常紧张，但如果我们能充分发挥CPU的处理能力，还是可以达到这个目标的。

首先，我们要确定基准测试的工具。我们最终确定使用SPDK自带的NVMe[性能测试工具](https://github.com/spdk/spdk/blob/master/examples/nvme/perf/perf.c)(位于examples/nvme/perf)。SPDK有一个fio插件，但fio本身并不是为这种量级的IO性能设计的。SPDK的NVMe性能测试工具的功能相对少一些，但专门为性能做了设计，可以达到千万量级的IO性能。

虽然这个性能测试工具已经非常优化，但还是有一些限制。譬如每发送一个IO需要一条divq指令，用来计算随机读IO的LBA地址。在我们的测试中，光这个地方就消耗了6%的CPU时钟周期。我们还没有开工，400个CPU周期就被扣掉了很大一块，但我们最终还是达成了目标。

在设计一个高性能的存储系统软件栈时，我们有4个关键的注意点：
```
不要线程间的协调（如：锁等）。
使用轮询而不是中断。
尽可能少的MMIO。
让最重要的数据在正确的时间进入cache。
```

NVMe协议有多个独立的队列，SPDK的设计是将NVMe队列分配给不同的线程，每个队列只有1个线程去访问，这就完全解决了第一个注意点，我们就不多说了。另外，OS的驱动程序无法将队列对分配给线程，因为OS驱动程序的生命周期比任何一个线程都长，并且系统上的线程数会比可用的队列数多得多。因此，OS通常将NVMe队列分配给CPU的core，core上的多个线程要通过锁来协调访问NVMe队列。虽然这样做可以大大减少锁的使用，但并没有完全消除。作为用户态应用的SPDK可以将队列直接分配给线程，从而完全避免使用锁。这会导致比较小的性能差异，但依然可以测量到。

# 重要的编译器选项

手工优化当然很有乐趣，但太耗精力了。在手工优化之前，我们要先利用编译器提供的所有的自动优化功能。SPDK支持clang和gcc，但本文关注在gcc，具体来说是这个版本：
```shell
gcc (GCC) 8.3.1 20190223 (Red Hat 8.3.1-2)
```

使用最新的编译器很重要，特别是当你计划在新硬件上跑SPDK。
目前，SPDK使用-O2级别优化。我们尝试了-O3，但并没有提高性能，反而让调试和性能分析更困难。
SPDK还有另外两个性能优化的选项，可以通过SPDK的configure脚本设置：
1. LTO: 链接时优化
2. PGO: 基于性能分析数据的优化

## LTO
LTO可以让链接器在链接之后做一遍优化，这使得链接器的内联函数优化可以突破编译文件的限制。对SPDK的NVMe驱动代码而言，其本身没有太多编译文件之间的调用，所以LTO不会有太多收益。但是SPDK的其他部分会很不一样。譬如SPDK的环境抽象层(EAL)，提供了一些POSIX不支持的系统级操作，如分配 DMA安全的内存。这个抽象层在编译时是可以被替换的，所以我们把所有这类函数实现放到一个编译文件中。一般这些函数只是对DPDK调用的封装，每个函数只有几行代码。链接时优化会正确地拿掉这薄薄的一层封装，而不是要我们手动地把这些函数实现转移到头文件里面。SPDK喜欢具有良好定义的接口的模块化设计，链接时优化可以让我们这样做，并且不会产生额外的开销。

在SPDK中可以按如下方法打开链接时优化：
```shell
./configure --enable-lto
make
```

## PGO
基于性能分析数据的优化，首先编译出可以记录性能分析数据的代码，然后跑一次基准测试并收集性能分析数据，接着结合这个性能分析数据再重新编译优化代码。这样的机制可以做出更好的优化决策。SPDK使用方法来启用PGO：
```shell
./configure --enable-pgo-capture
make
<run benchmark>
./configure --enable-pgo-use
make
```

基准测试可以是任何关键路径上面的压力测试。实际操作中，我们可以看到PGO把IO路径上的函数分成“热”和“冷”函数，然后尽量优化那些“热”函数。PGO也可以和LTO结合使用，这样那些“热”函数会内联到其他函数中，并突破编译文件的限制。按照这样编译方法生成的SPDK的nvme性能测试工具，其IO路径的调用栈会很浅。

这里报告的基准测试结果，SPDK只使用了LTO，但没有使用PGO。PGO可以优化性能，但它所使用的基准测试集未必会给每一个用户生成最理想的优化代码。我们觉得这有点像偷跑，不公平。但我们也要提醒使用者确实有这样一种易于使用的编译优化方法。

# 不要中断我！

禁用中断是一种开发高速IO设备软件的祖传秘籍，很多OS也开始在存储系统软件栈中应用这个技巧。响应中断的开销很高，CPU流水要先停下来，切换堆栈，切换中断模式，跳转并执行中断，完了再反着来一遍，才能继续执行响应中断前的指令。这个过程很慢，而且对CPU cache很不友好。对于完成一个IO需要几个毫秒的慢速存储设备，中断时一个好东西，CPU发完IO之后就可以洗洗睡了。但对于微妙级别的高速存储设备，我们再也不能让CPU停下来去处理中断了。

相反，SPDK通过轮询来回收所有IO。具体来说，NVMe驱动程序的用户必须显式调用spdk_nvme_qpair_process_completions()来检查已完成的IO。这并不意味着SPDK的应用程序会经常空等，最有效的模式是把检查IO完成和其他工作交织起来复用CPU资源。

**SPDK通过轮询完成所有IO。**

# 最小化MMIO的技巧

与AHCI等旧的规范相比，NVMe规范旨在显着减少所需MMIO的数量。AHCI的每个IO需要多达7次MMIO操作（其中许多是读操作），而NVMe只需要在发送和回收命令时各通过MMIO写一次队列的doorbell。MMIO写是post写，所以CPU在向PCIe设备发出写操作后不用阻塞等待其响应。所以MMIO写比MMIO读要快很多，但依然是一个相当大的开销。

多年来，网络设备找到很多减少MMIO的新技术，NVMe和SPDK也受此启发。事实上，SPDK的名字也是在刻意向DPDK看齐。以前存储设备不需要太考虑MMIO，因为这些慢速设备还不足以让MMIO成为性能瓶颈。然而，随着SPDK和告诉NVMe SSD的出现，情况发生了改变。

当CPU在做一次MMIO写操作时，CPU会生成一个请求，并将其放入一个硬件队列中，然后这个请求会通过PCIe总线发往设备。上述硬件队列的深度取决于特定的平台，通常服务器平台的队列会深一些。如果CPU产生太多MMIO操作并要填满这个硬件队列，CPU会阻塞等待这个队列资源的释放。

**如果驱动程序在发送命令和回收命令时各执行一次MMIO，那么在大多数平台上性能不会超过400万IOPS。**

我们第一个最小化MMIO开销的策略是在函数spdk_nvme_qpair_process_completions()中实现的。这个函数会遍历NVMe完成队列CQ，并找到所有P-bit翻转的命令返回项。我们可以为每一个命令返回项更新一次CQ doorbell。但为了避免太多MMIO，我们会在这个函数里面先处理完所有已完成命令，然后在函数结尾的地方一次性更新doorbell。这是一个相当常规的操作，现在几乎所有NVMe驱动都是这样做的。

但是，SPDK可以利用轮询来做更多优化。在创建NVMe队列的时候，用户可以声明他们只想在spdk_nvme_qpair_process_completions()函数里面更新doorbell。然后，用户可以发送大量IO，譬如通过spdk_nvme_ns_cmd_read调用，最后检查命令时候完成并更新doorbell。这样，在发送IO是，只需要将命令填入发送队列就可以返回了。一次性发送8条命令，就可以把MMIO写次数减少到1/8。一次发送32条命令，就可以吧MMIO写次数减少到1/32。在会产生巨大的性能提升。在上面的基准测试中，如果没有这个改进，IOPS只有289万，而不是1039万。

避免MMIO最后也是最厉害的一招是在回收队列。我们前面已经在一次调用里面用一次MMIO批量完成所有doorbell更新，但其实我们可以把更新doorbel推迟得更久一些。事实上，我们可以一直等到设备需要更多CQ资源的时候，我们才更新doorbell告诉设备这些CQ资源已经用完了。SPDK可以通过简单的计算得到这样的时间点。举个例子，如果一个完成队列有1024个资源，用户发送32条命令并完成，我们其实不需要让设备知道我们已经回收了32个CQ资源，完成队列还有992个资源可用。接着发送更多命令，SPDK可以计算出什么时候发送的新命令会没有CQ资源可用，这个时候才去更新doorbell。然后在很重负载的情况下，例如我们这里展示的每秒千万次IO，每次调用spdk_nvme_qpair_process_completions()都会找到30到50个完成的命令，因此简单地在一次处理完成命令的函数调用中批量更新doorbell能带给我们很大程度的优化。这里提到的技术对大压力的情况用处不大，但当队列深度比较浅的时候可能有用，因为每次调用处理完成命令的个数比较少。

结合所有这些技术，SPDK执行的MMIO写入数量远远少于其他NVMe驱动程序，这是实现SPDK高性能过程中的最大的一个改进。

# 最大化CPU cache的作用

代码小了就会快，因为可以保持在cache里面。CPU有三级cache，L1/L2/L3。每一级的cache容量变大，但访问延时也会变大。L1 cache切分为数据cache和指令cache。

**优化的目标是在正确的时间让正确的数据出现在L1数据cache中。**

任何时候访问数据，CPU都会把一整条cache line的数据拉入cache。我们的平台上面cache line是64字节。因为cache的容量有限，所以打入一条cache line经常会导致把另外一条cache line刷出cache，而这条被刷出的cache有可能又会被访问到。我们花很多精力来降低这种cache line进进出出的机会。

SPDK驱动采用了一些技巧。最基本的技术是结构体的定义：我们可以通过调整结构体数据的排布，让尽更多数据放在一条cache line上面。我们经常使用dwarves工具博里面的pahole来检查我们的数据结构，它能找出编译器自动插入的填充数据，这样我们就可以调整数据结构以填补这些空洞。手工调整数据结构会比编译器pack数据结构的效果更好，因为手工调整后的数据还是对齐的。pahole工具的输出长这样：
![](https://spdk.io/img/blog/pahole.png)

右侧显示每个数据成员的大小以及偏移量，同时也标记出cache line的边界。

除此之外，我们还有一些更复杂的手段。譬如，驱动程序的代码很多都在做错误处理。我们要特意把经常访问到的分支（热分支）上的数据放到同一条cache line上面，其他错误处理相关（冷分支）的数据放到另外的cache line上面。这样总体上访问不同cache line的数量会减少，使得更多热数据可以保持在cache中。

**将数据组织到热分支和冷分支的cache line中。**

除了冷热分支数据的分离，我们也把发送命令和回收命令相关的数据分离开。命令发送在调用API的时候自动向下将IO发送到设备，之后在轮询中回收完成的命令。通常，我们可以有几个发送和回收共用的cache line，以及发送和回收各自独立的cache line，这样也可以减少cache line的进进出出。

**将数据组织到发送和回收的cache line中**

还记得吗，我们处理每一条IO只有400个时钟周期，这意味根本不允许让CPU阻塞在读数据上。SPDK处理每一个IO会访问平均5条cache line（后文预取一节会详细讲解）。这个基准测试中，我们有21块SSD，队列深度为128，也就是说在任何一个时间点上会用到13400（128 * 5 * 21）条cache line，这部分大小是840KB。再加上代码和其他一些数据，我们的CPU的L2 cache也装不下（8280L CPU每个核的L2 cache为1MB）。所以，现在的关键是我们的代码要能够提前把要用到的cache line装载到L1或L2 cache里面，这样才能避免CPU阻塞。我们接下来重点解决这个问题。

## 依赖性加载

现代CPU需要靠预测来提高性能。在CPU流水线中，指令在被执行之前就会去读相关的数据，这样数据有可能在指令执行的时候就已经在cache里面了。软件能否让这种预测的读取数据不产生阻塞是十分关键的。这里有一段未经优化的代码：
```c
struct nvme_request {
	spdk_nvme_cmd_cb cb_fn; /* Callback function */
	void *cb_arg;
};

struct nvme_tracker {
	struct nvme_request *req;

	/* Other stuff */

	uint8_t padding[...]; /* The prp entry begins on the second cache line of the tracker */

	uint64_t prp[NVME_MAX_PRP_LIST_ENTRIES];
};
```
NVMe完成队列包含了若干完成数据。完成数据包含了一个SPDK发送命令时提供的cid。SPDK分配了一个tracker对象的数组，cid是其下标。SPDK允许用户发送多余队列深度个数的请求，并且NVMe允许命令乱序完成。而且，tracker对象包含了PRP列表（是一种简单的映射内存数据的散列表）。所以tracker对象会比request对象大很多，并且tracker对象要在DMA内存中分配使得可以通过DMA传输这些PRP列表。这需要这种三级结构层次结构。

检查命令完成时，SPDK将执行以下操作：
```c
if (cqe->phase == phase_flipped) {
	struct tracker *tr = tracker_array[cqe->cid];

	struct request *req = tr->req;

	req->cb_fn(req->cb_arg);
}
```

如果我们自信脑补一下预测这些数据加载，大概会是这样：
```
1. 加载cqe以读Phase位和cid。
2. 加载tracker：依赖于cid以计算tracker对象的地址
3. 加载request：依赖于tracker
4. 用户回调函数：依赖于request
```
我们可以看到CPU无法有效的预测加载数据，所有加载都必须一个个进行。不过tracker结构里面还有一些空位可以利用：
```c
struct nvme_request {
	spdk_nvme_cmd_cb cb_fn; /* Callback function */
	void *cb_arg;
};

struct nvme_tracker {
	struct nvme_request *req;

	spdk_nvme_cmd_cb cb_fn; /* Callback function */
	void *cb_arg;

	/* Other stuff */

	uint64_t prp[NVME_MAX_PRP_LIST_ENTRIES];
};
```
我们在提交命令的时候，可以把cb_fn和cb_arg复制到tracker结构中。这个过程的开销很小，因为tracker结构这时候刚建立，还在cache中。这样，在回收命令的时候，CPU可以稍微做一些有用的预测了。
```
1. 加载cqe以读Phase位和cid。
2. 加载tracker：依赖于cid以计算tracker对象的地址
3. 加载request：依赖于tracker
4. 用户回调函数：依赖于tracker
```
关键是第4步，现在不再依赖第3步的request结构了，在第3步之前就可以进行预测加载。通常在用户回调函数里面会先检查一些数据，然后才会用到request结构的数据，这个延迟可以让request数据在被用到前就完成加载。像SPDK这样高度优化的软件栈，这些优化看似很小，但影响巨大。就说这个改动，可以产生500K IOPS的性能提升。

**避免链式的依赖性的数据加载。**

## 预取

预取是一种在需要用到之前就把数据加载到L1 cache的技术。这样可以避免CPU阻塞在等待数据加载到cache。在上面这个基准测试中，我们任何时刻都有2688个待处理IO，每个IO有3个相关的数据结构：
* struct perf_task：这是性能测试工具的数据结构，关键路径上用到1条cache line。
* struct nvme_request：这是transport无关的数据结构，关键路径上用到3条cache line。
* struct nvme_tracker：这是给PCIe transport创建的数据结构，关键路径上用到1条cache line。
这部分代码已经做过充分优化，使得关键路径访问的cache line尽量少，所以这个方向上优化空间不大。我们看一下Platinum 8280LCPU的cache规格：
```
L1缓存: 32KB或512个cache line
L2缓存：1024KB或16384个cache line
L3缓存：39MB，或大约630K个cache line
```
现在回到那些2688个IO。每个IO使用5条cache line，乘起来就是13400条cache line。考虑到其他数据用到的cache line，以及cache的关联方式，毫无疑问，我们会有相当大的几率在L2中找不到需要的数据。这个时候加载数据的成本就会很大，即便能在L3 cache中找到数据，也要消耗大概20ns。我们一共只有400个时钟周期来处理一条IO，对4GHz的CPU就是100ns。所以，任何L2 miss都是不可接受的，这时就需要预取来解决问题了。

我们主要在nvme_tracker结构上面用到了预取优化。像前面讲到的回收完成命令的过程，SPDK会轮询完成队列里面的项目，找到cid，并用cid来索引到nvme_tracker对象。nvme_tracker对象指向了关联的nvme_request对象以及用户的回调函数及参数。当我们在一个线程中操作大量SSD时，nvme_tracker对象有很大几率被换出L1甚至L2。所以我们在要用到这些数据之前的某个时间点就要去预取nvme_trakcer对象。很不幸，存储的IO是乱序返回的，我们无法知道去预取哪一个nvme_tracker。怎么办？

有一个好的办法。事实上，当我们轮询完成队列的时候，很少会只看到一个完成命令。当一次处理很多条完成命令的时候，我们可以提前去预取下一条完成命令的nvme_tracker数据。举个例子，完成队列里面有3条命令要处理：
```
* 得到完成命令1的tracker
* 预取完成命令2的tracker
* 处理命令1
* 得到完成命令2的tracker
* 预取完成命令3的tracker
* 处理命令2
* 得到完成命令3的tracker
* 处理命令3
```

当CPU还是处理前面的完成命令的时候，我们就可以通过预取完成命令2和3的tracker，把数据加载的延迟隐藏起来。只要队列深度是2就可以应用这个技巧，相当有效。

**在批处理中提前触发预取。**

## Non-Temporal Writes

我们会先在request结构中构建每一条命令，然后拷贝到发送队列。这种模式下，CPU从来不会读发送队列，这是写，然后设备启动DMA。以为CPU不会从发送队列中读数据，所以cache的用处不大。

对于每个命令，我们首先将命令构建到请求结构中的临时空间中，然后在可用时将其复制到命令提交队列槽中。在这个方案中，CPU根本不会最终读取提交队列中的任何内存 - 它只会写入它，然后设备会从该位置执行DMA。由于CPU从不读取该内存，因此CPU缓存不会带来太多好处。

这种情况下量化CPU cache的作用有些微妙。拷贝数据到发送队列中，不同的指令集会有不同的策略。最简单的是：
```c
uint64_t *d64 = (uint64_t *)dst;
uint64_t *s64 = (const uin64_t *)src;

d64[0] = s64[0];
d64[1] = s64[1];
d64[2] = s64[2];
d64[3] = s64[3];
d64[4] = s64[4];
d64[5] = s64[5];
d64[6] = s64[6];
d64[7] = s64[7];
```

编译器对这些赋值操作生成最简单的代码是8对64位的load和mov指令。如果有SSE2指令集，我们可以这样写：
```c
#if defined(__SSE2__)
	__m128i *d128 = (__m128i *)dst;
	const __m128i *s128 = (const __m128i *)src;

	_mm_store_si128(&d128[0], _mm_load_si128(&s128[0]));
	_mm_store_si128(&d128[1], _mm_load_si128(&s128[1]));
	_mm_store_si128(&d128[2], _mm_load_si128(&s128[2]));
	_mm_store_si128(&d128[3], _mm_load_si128(&s128[3]));
#else
	*dst = *src;
#endif
```

这样会生成4对128位操作，而不是8对64位操作。通常，指令越少，速度越快（并不绝对！）。

最重要的是，store指令将数据写入cache line，CPU需要先把这条目标cache line加载到L1 data cache。load指令也会把源数据的cache line加载到L1 cache，不过我们刚刚在构建命令结构，所以源数据的cache line应该已经在L1 cache里面了。

写数据到cache肯定比写到主内存要快，但如果这个数据还不在L1 cache里面，那加载cache line也会抵消一部分速度。DMA也可以直接从cache传输数据，并不一定要经过主存，这样可能会快一些些，但基准测试的结果表明差异可以忽略不计。

上面讲了一大堆，结论是我们要在这种情况下绕过CPU缓存，这样可以避免把其他更有用的数据刷出cache。好在x86提供了这样一组操作，称为“non-temporal”写：直接写入主存，绕过cache。这正是我们想要的！代码如下：
```c
#if defined(__SSE2__)
	__m128i *d128 = (__m128i *)dst;
	const __m128i *s128 = (const __m128i *)src;

	_mm_stream_si128(&d128[0], _mm_load_si128(&s128[0]));
	_mm_stream_si128(&d128[1], _mm_load_si128(&s128[1]));
	_mm_stream_si128(&d128[2], _mm_load_si128(&s128[2]));
	_mm_stream_si128(&d128[3], _mm_load_si128(&s128[3]));
#else
	*dst = *src;
#endif
}
```

这些指令可以连续写64字节数据，但不会动到L1 data cache，让其他更有用的数据留在cache里面。在我们这里基准测试中，这里提供了2.5％的性能提升。

# 下一步的工作

这篇文章是对我们达到一个里程别的庆祝，单线程1000万IOPS！那下一步呢？

在SPDK软件栈的上层部分还有很多地方可以优化，我们以后的文章会关注这部分。但在NVMe驱动部分我们仍然有一些想法还没有实现。

第一个，我们可以改变轮询完成队列Phase位的方式。每个完成命令项目是16字节，4个项目组成一条cache line。这部分内存CPU会去读，同时NVMe SSD设备会通过PCIe去写。因为每次写完成命令项目都是一部分cache line，NVMe SSD必须通过RMW（读改写）的方式来更新。当SSD发出一个partial write，这个请求会等候在PCIe的队列中，（因为我们有1千万IOPS）。等轮到这个请求后，会立刻读入cache line（从主存读入数据会很快，因为这个基准测试中SSD在忙着写数据到主存）。然后SSD会更新cache line并写回到主存（Intel平台通过DDIO直接写回到L3 cache），这个最终的写请求还是会等候在PCIe队列中。不幸的是，如果这个时候SPDK轮询到这条cache line，这条cache line又会回到CPU。这样在PCIe在处理这条最终的写请求时，又会发现cache line被标志为无效，需要再读一次，这样会阻塞队列中的其他请求。

第一个方法是用cache line对齐的方式一次读4条完成命令项目到堆栈，然后在堆栈里面处理这4条项目，而不用在完成队列里面反复读数据。这样会减少CPU访问这条cache line的时间，就能减少上面这种CPU和PCIe设备竞争cache line的机会。

另一种方法是把完成命令项目改成和cache line一样的的大小，但是这个影响的面比较广，而且可能还不如一次读4条完成项目的性能。需要看进一步测试的结果。

代码中的另外一个热点发生在调用用户的回调函数。在前面依赖性加载和预取部分我们提到处理完成命令的过程：
```
1. 加载cqe以读Phase位和cid。
2. 加载tracker：依赖于cid以计算tracker对象的地址
3. 加载request：依赖于tracker
4. 用户回调函数：依赖于tracker
```
另外，用户提交IO请求时会提供一个函数指针和context参数指针。我们在第4步中调用回调函数是，I / O时，它们提供函数指针和可选的指向不透明上下文的指针。当我们在步骤4中调用完成回调时，用户的回调函数几乎总会立刻求取context指针。前面的优化已经提前预取了tracker结构，但我们也希望同样提前预取用户的回调函数和context结构。所以我们把前面的两级预取拓展到三级预取。大概的算法如下：

初始阶段：
```
* 获取完成命令1的tracker
* 预取完成命令2的tracker
* 预取完成命令3的tracker 
* 处理完成命令1
* 获取完成命令2的tracker
* 获取完成命令3的tracker
* 预取完成命令3的request, 回调，以及context
* 预取完成命令4的tracker 
* 处理完成命令2
```

稳定阶段：
```
* 获取完成命令＃{i}的tracker
* 获取完成命令＃{i+1}的tracker
* 预取完成命令＃{i+1}的request, 回调，以及context
* 预取完成命令＃{i + 2}的tracker 
* 处理完成命令＃{i}
* i=i+1，重复
```

这需要每次至少轮询3个完成命令项目才能看到效果，但在我们的基准测试中，通常每次回处理30-50条完成命令项目。

# 总结

SPDK开发是一项团队工作，这些技术凝聚了许多人许多年的努力。有很多贡献者参与进来，我们感谢每一位贡献者。但我们特别要感谢Vishal Verma和John Kariuki完成所有基准测试和系统设置的工具，以及Greg Tucker提供了各种x86 CPU指令的深刻见解和取舍。