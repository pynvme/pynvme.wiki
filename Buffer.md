我们在上一个例子中见过Buffer类，我们现在来进一步了解这个类。

```python
def test_buffer():
    buf = d.Buffer(512, 'ascii table')
    logging.info("physical address of buffer: 0x%lx" % buf.phys_addr)
    
    for i in range(512):
        buf[i] = i%256
    print(buf.dump(128))
    
    buf = d.Buffer(32, 'all 1', pvalue=1, ptype=0)
    print(buf.dump())
    
    buf = d.Buffer(32, 'fixed', pvalue=0x12345678, ptype=32)
    print(buf.dump())
    
    buf = d.Buffer(32, 'random', pvalue=100, ptype=0xbeef)
    print(buf.dump())
    buf = d.Buffer(32, 'random', pvalue=100, ptype=0xbeef)
    print(buf.dump())
```

```shell
laptop:~/pynvme▶ sudo python3 -m pytest scripts/test_examples.py::test_buffer --pciaddr=3d:00.0 -s
================================= test session starts =================================
platform linux -- Python 3.8.2, pytest-5.4.1, py-1.8.1, pluggy-0.13.1
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.8.1
collected 1 item                                                                      

scripts/test_examples.py::test_buffer 
----------------------------------- live log setup ------------------------------------
[2020-05-10 18:10:13.408] INFO script(68): setup random seed: 0x6fad4870
------------------------------------ live log call ------------------------------------
[2020-05-10 18:10:13.409] INFO test_buffer(11): physical address of buffer: 0x1769e9000
00000000  00 01 02 03 04 05 06 07  08 09 0a 0b 0c 0d 0e 0f  ................
00000010  10 11 12 13 14 15 16 17  18 19 1a 1b 1c 1d 1e 1f  ................
00000020  20 21 22 23 24 25 26 27  28 29 2a 2b 2c 2d 2e 2f   !"#$%&'()*+,-./
00000030  30 31 32 33 34 35 36 37  38 39 3a 3b 3c 3d 3e 3f  0123456789:;<=>?
00000040  40 41 42 43 44 45 46 47  48 49 4a 4b 4c 4d 4e 4f  @ABCDEFGHIJKLMNO
00000050  50 51 52 53 54 55 56 57  58 59 5a 5b 5c 5d 5e 5f  PQRSTUVWXYZ[\]^_
00000060  60 61 62 63 64 65 66 67  68 69 6a 6b 6c 6d 6e 6f  `abcdefghijklmno
00000070  70 71 72 73 74 75 76 77  78 79 7a 7b 7c 7d 7e 7f  pqrstuvwxyz{|}~.

00000000  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  ................
00000010  ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff  ................

00000000  78 56 34 12 78 56 34 12  78 56 34 12 78 56 34 12  xV4.xV4.xV4.xV4.
00000010  78 56 34 12 78 56 34 12  78 56 34 12 78 56 34 12  xV4.xV4.xV4.xV4.

00000000  d2 8b 0c 12 8a 4e 53 84  51 a4 7d ce 92 fb a6 34  .....NS.Q.}....4
00000010  30 d9 a3 c7 6a bc 28 a3  ea 14 7f 72 7d d0 78 af  0...j.(....r}.x.

00000000  06 6e ba 97 5c f6 b2 d9  fc cf bf d9 c5 30 49 9b  .n..\........0I.
00000010  92 fc 28 32 2e 26 e4 1e  91 83 e0 de 6b a7 82 f0  ..(2.&......k...

PASSED
---------------------------------- live log teardown ----------------------------------
[2020-05-10 18:10:13.411] INFO script(70): test duration: 0.002 sec


================================== 1 passed in 0.12s ==================================
```
