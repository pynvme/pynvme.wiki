这篇文章我们还是继续看ioworker。通常，我们测试IO的时候只考虑读写两种IO，所以ioworker提供了参数read_percentage来指定读写的比列。但是现在trim操作也成为测试的一个重点，NVMe规范里面更是提供了其他种类的IO操作。ioworker可以发送任意类型的IO，并且指定不同类型IO的百分比。来看这个例子。

```python
def test_ioworker_op_dict_trim(nvme0n1):
    cmdlog_list = [None]*10000  #L2
    op_percentage = {2: 40, 9: 30, 1: 30}  #L3
    nvme0n1.ioworker(io_size=8,
                     io_count=10000,  #L5
                     op_percentage=op_percentage,
                     output_cmdlog_list=cmdlog_list).start().close()  #L7
    
    op_log = [c[2] for c in cmdlog_list]  #L9
    for op in (2, 9, 1):
        logging.info("occurrence of %d: %d" % (op, op_log.count(op)))
```
* L2. 建立一个长度为10,000的空List。
* L3. 用一个dict指定3种类型的IO，key是IO的操作符，value是该种IO数量的百分比。分别是40%的读，30%的trim和30%的写。
* L5. 定义ioworker发送10,000个IO。
* L7. 启动这个ioworker，并且在结束后返回命令记录的列表，包含发送的10,000个IO的信息。
* L9. 将这10,000个IO的操作符提取出来，并统计3种类型的IO的实际发送数量。

从下面的测试log可以看到，下发IO的实际数量基本上是符合脚本定义的。通过这种方式，我们可以在ioworker里面发送任意操作符的IO。

```python
cwd: /home/cranechu/pynvme/
cmd: sudo python3 -B -m pytest --color=yes --pciaddr=3d:00.0 'scripts/cookbook.py::test_ioworker_op_dict_trim'

============================= test session starts ==============================
platform linux -- Python 3.8.2, pytest-5.4.1, py-1.8.1, pluggy-0.13.1
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.8.1
collected 1 item                                                               

scripts/cookbook.py::test_ioworker_op_dict_trim 
-------------------------------- live log setup --------------------------------
[2020-05-22 18:19:06.442] INFO script(65): setup random seed: 0xf58b396d
-------------------------------- live log call ---------------------------------
[2020-05-22 18:19:07.322] INFO test_ioworker_op_dict_trim(433): occurrence of 2: 4005
[2020-05-22 18:19:07.322] INFO test_ioworker_op_dict_trim(433): occurrence of 9: 2989
[2020-05-22 18:19:07.323] INFO test_ioworker_op_dict_trim(433): occurrence of 1: 3006
PASSED                                                                   [100%]
------------------------------ live log teardown -------------------------------
[2020-05-22 18:19:07.325] INFO script(67): test duration: 0.884 sec


============================== 1 passed in 0.97s ===============================
```