在JEDEC耐久性测试中，client产品的测试是通过回放一段预先录制的IO序列来实现的，JEDEC称之为master trace。pynvme可以回放这个master trace。但是pynvme更进一步，提供了全新的IO记录和回放的工具。pynvme解决了JEDEC trace的一些局限：
1. 只支持read, write, trim命令。pynvme支持更多类型的IO命令。
2. trim命令只能附带1个range。pynvme支持记录trim命令的整个range列表。
2. 没有timestamp。pynvme记录IO时会带上时间信息，并按照这个时间来回放IO。
3. 只有1个queue，属于SATA时代的trace。pynvme支持多个IO queue的trace抓取和回放。
4. 不提供抓取trace的工具。pynvme基于QEMU的虚拟NVMe设备，提供并开源了抓取IO的功能。
另外，由于是在虚拟机下抓取IO，所以理论上可以抓取任意OS和应用软件的IO序列。
下图是IO记录和回放的基本概念：

也许你们已经猜到了，pynvme回放IO的功能也是通过ioworker实现的。下面这个脚本演示了相关参数的使用方法。

