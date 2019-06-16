
# test process



# ioworker scripts

```python
@pytest.mark.parametrize("qcount", [1, 2, 4])
def test_ioworker_iops_multiple_queue(nvme0n1, qcount):
    l = []
    io_total = 0
    for i in range(qcount):
        a = nvme0n1.ioworker(io_size=8, lba_align=8,
                             lba_random=False, qdepth=64,
                             read_percentage=100, time=10).start()
        l.append(a)

    for a in l:
        r = a.close()
        io_total += (r.io_count_read+r.io_count_write)

    logging.info("Q %d IOPS: %dK" % (qcount, io_total/10000))

def test_ioworker_output_io_per_latency(nvme0n1, nvme0):
    output_percentile_latency = dict.fromkeys([1, 5, 10, 20, 30, 40, 50, 60, 70, 80, 90, 95, 99, 99.5, 99.9, 99.95, 99.99])
    r = nvme0n1.ioworker(io_size=8, lba_align=8,
                         lba_random=False, qdepth=64,
                         read_percentage=100, time=10,
                         output_percentile_latency=output_percentile_latency).start().close()
    logging.info(output_percentile_latency)
```

# ioworker data

```
sudo python3 -B -m pytest driver_test.py::test_ioworker_iops_multiple_queue --pciaddr=01:00.0 -s -x -v -r Efsx
============================= test session starts ==============================
platform linux -- Python 3.6.8, pytest-4.6.3, py-1.8.0, pluggy-0.12.0 -- /bin/python3
cachedir: .pytest_cache
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.7.1
collecting ... collected 3 items

driver_test.py::test_ioworker_iops_multiple_queue[1] 
-------------------------------- live log setup --------------------------------
[2019-06-16 10:06:29.181] INFO pciaddr(19): running tests on DUT 01:00.0
-------------------------------- live log call ---------------------------------
[2019-06-16 10:06:41.036] INFO test_ioworker_iops_multiple_queue(1193): Q 1 IOPS: 358K
PASSED
------------------------------ live log teardown -------------------------------
[2019-06-16 10:06:41.038] INFO script(33): test duration: 11.272 sec

driver_test.py::test_ioworker_iops_multiple_queue[2] 
-------------------------------- live log call ---------------------------------
[2019-06-16 10:06:52.485] INFO test_ioworker_iops_multiple_queue(1193): Q 2 IOPS: 359K
PASSED
------------------------------ live log teardown -------------------------------
[2019-06-16 10:06:52.488] INFO script(33): test duration: 11.448 sec

driver_test.py::test_ioworker_iops_multiple_queue[4] 
-------------------------------- live log call ---------------------------------
[2019-06-16 10:07:04.868] INFO test_ioworker_iops_multiple_queue(1193): Q 4 IOPS: 359K
PASSED
------------------------------ live log teardown -------------------------------
[2019-06-16 10:07:04.872] INFO script(33): test duration: 12.379 sec


========================== 3 passed in 35.93 seconds ===========================
```

```
sudo python3 -B -m pytest driver_test.py::test_ioworker_iops_multiple_queue --pciaddr=01:00.0 -s -x -v -r Efsx
============================= test session starts ==============================
platform linux -- Python 3.6.8, pytest-4.6.3, py-1.8.0, pluggy-0.12.0 -- /bin/python3
cachedir: .pytest_cache
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.7.1
collecting ... collected 3 items

driver_test.py::test_ioworker_iops_multiple_queue[1] 
-------------------------------- live log setup --------------------------------
[2019-06-16 10:08:15.640] INFO pciaddr(19): running tests on DUT 01:00.0
-------------------------------- live log call ---------------------------------
[2019-06-16 10:08:27.504] INFO test_ioworker_iops_multiple_queue(1193): Q 1 IOPS: 358K
PASSED
------------------------------ live log teardown -------------------------------
[2019-06-16 10:08:27.506] INFO script(33): test duration: 11.276 sec

driver_test.py::test_ioworker_iops_multiple_queue[2] 
-------------------------------- live log call ---------------------------------
[2019-06-16 10:08:38.953] INFO test_ioworker_iops_multiple_queue(1193): Q 2 IOPS: 358K
PASSED
------------------------------ live log teardown -------------------------------
[2019-06-16 10:08:38.956] INFO script(33): test duration: 11.448 sec

driver_test.py::test_ioworker_iops_multiple_queue[4] 
-------------------------------- live log call ---------------------------------
[2019-06-16 10:08:51.306] INFO test_ioworker_iops_multiple_queue(1193): Q 4 IOPS: 359K
PASSED
------------------------------ live log teardown -------------------------------
[2019-06-16 10:08:51.310] INFO script(33): test duration: 12.349 sec


========================== 3 passed in 35.93 seconds ===========================
```

```
sudo python3 -B -m pytest driver_test.py::test_ioworker_iops_multiple_queue --pciaddr=01:00.0 -s -x -v -r Efsx
============================= test session starts ==============================
platform linux -- Python 3.6.8, pytest-4.6.3, py-1.8.0, pluggy-0.12.0 -- /bin/python3
cachedir: .pytest_cache
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.7.1
collecting ... collected 3 items

driver_test.py::test_ioworker_iops_multiple_queue[1] 
-------------------------------- live log setup --------------------------------
[2019-06-16 10:09:41.658] INFO pciaddr(19): running tests on DUT 01:00.0
-------------------------------- live log call ---------------------------------
[2019-06-16 10:09:53.580] INFO test_ioworker_iops_multiple_queue(1193): Q 1 IOPS: 358K
PASSED
------------------------------ live log teardown -------------------------------
[2019-06-16 10:09:53.581] INFO script(33): test duration: 11.327 sec

driver_test.py::test_ioworker_iops_multiple_queue[2] 
-------------------------------- live log call ---------------------------------
[2019-06-16 10:10:05.049] INFO test_ioworker_iops_multiple_queue(1193): Q 2 IOPS: 356K
PASSED
------------------------------ live log teardown -------------------------------
[2019-06-16 10:10:05.052] INFO script(33): test duration: 11.468 sec

driver_test.py::test_ioworker_iops_multiple_queue[4] 
-------------------------------- live log call ---------------------------------
[2019-06-16 10:10:17.436] INFO test_ioworker_iops_multiple_queue(1193): Q 4 IOPS: 359K
PASSED
------------------------------ live log teardown -------------------------------
[2019-06-16 10:10:17.440] INFO script(33): test duration: 12.384 sec


========================== 3 passed in 36.04 seconds ===========================
```

```
sudo python3 -B -m pytest driver_test.py::test_ioworker_output_io_per_latency --pciaddr=01:00.0 -s -x -v -r Efsx
============================= test session starts ==============================
platform linux -- Python 3.6.8, pytest-4.6.3, py-1.8.0, pluggy-0.12.0 -- /bin/python3
cachedir: .pytest_cache
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.7.1
collecting ... collected 1 item

driver_test.py::test_ioworker_output_io_per_latency 
-------------------------------- live log setup --------------------------------
[2019-06-16 10:11:23.088] INFO pciaddr(19): running tests on DUT 01:00.0
-------------------------------- live log call ---------------------------------
[2019-06-16 10:11:23.673] INFO test_ioworker_output_io_per_latency(1102): {1: None, 5: None, 10: None, 20: None, 30: None, 40: None, 50: None, 60: None, 70: None, 80: None, 90: None, 95: None, 99: None, 99.5: None, 99.9: None, 99.95: None, 99.99: None}
[2019-06-16 10:11:35.202] INFO test_ioworker_output_io_per_latency(1107): {1: 171, 5: 172, 10: 173, 20: 174, 30: 174, 40: 174, 50: 175, 60: 177, 70: 183, 80: 184, 90: 185, 95: 186, 99: 190, 99.5: 196, 99.9: 246, 99.95: 282, 99.99: 630}
[2019-06-16 10:11:35.202] INFO test_ioworker_output_io_per_latency(1108): {'io_count_read': 3582615, 'io_count_write': 0, 'mseconds': 10000, 'latency_max_us': 773, 'error': 0, 'latency_average_us': 178, 'latency_distribution_grouped_unit_us': 2, 'latency_distribution_grouped': [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 399, 400, 72, 85, 142, 69, 65, 94, 116, 165, 148, 183, 164, 211, 146, 167, 191, 209, 201, 185, 292, 454, 1152, 3131, 6202, 9106, 62991, 627442, 1152387, 286798, 61241, 111841, 411070, 643256, 141509, 20480, 13324, 5373, 2680, 3118, 3395]}
PASSED
------------------------------ live log teardown -------------------------------
[2019-06-16 10:11:35.204] INFO script(33): test duration: 11.531 sec
```

```
sudo python3 -B -m pytest driver_test.py::test_ioworker_output_io_per_latency --pciaddr=01:00.0 -s -x -v -r Efsx
============================= test session starts ==============================
platform linux -- Python 3.6.8, pytest-4.6.3, py-1.8.0, pluggy-0.12.0 -- /bin/python3
cachedir: .pytest_cache
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.7.1
collecting ... collected 1 item

driver_test.py::test_ioworker_output_io_per_latency 
-------------------------------- live log setup --------------------------------
[2019-06-16 10:12:56.626] INFO pciaddr(19): running tests on DUT 01:00.0
-------------------------------- live log call ---------------------------------
[2019-06-16 10:12:57.212] INFO test_ioworker_output_io_per_latency(1102): {1: None, 5: None, 10: None, 20: None, 30: None, 40: None, 50: None, 60: None, 70: None, 80: None, 90: None, 95: None, 99: None, 99.5: None, 99.9: None, 99.95: None, 99.99: None}
[2019-06-16 10:13:08.753] INFO test_ioworker_output_io_per_latency(1107): {1: 171, 5: 172, 10: 173, 20: 173, 30: 174, 40: 174, 50: 175, 60: 177, 70: 182, 80: 184, 90: 184, 95: 185, 99: 189, 99.5: 194, 99.9: 229, 99.95: 280, 99.99: 628}
[2019-06-16 10:13:08.754] INFO test_ioworker_output_io_per_latency(1108): {'io_count_read': 3589065, 'io_count_write': 0, 'mseconds': 10000, 'latency_max_us': 943, 'error': 0, 'latency_average_us': 177, 'latency_distribution_grouped_unit_us': 2, 'latency_distribution_grouped': [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 5, 119, 94, 165, 71, 60, 50, 78, 80, 215, 459, 608, 138, 133, 137, 178, 287, 280, 393, 510, 479, 465, 634, 1306, 2556, 4474, 7645, 75163, 760294, 1091208, 232173, 55609, 124380, 496058, 595365, 93012, 13203, 8246, 3677, 2185, 2873, 2660]}
PASSED
------------------------------ live log teardown -------------------------------
[2019-06-16 10:13:08.755] INFO script(33): test duration: 11.543 sec


========================== 1 passed in 12.37 seconds ===========================
```

```
sudo python3 -B -m pytest driver_test.py::test_ioworker_output_io_per_latency --pciaddr=01:00.0 -s -x -v -r Efsx
============================= test session starts ==============================
platform linux -- Python 3.6.8, pytest-4.6.3, py-1.8.0, pluggy-0.12.0 -- /bin/python3
cachedir: .pytest_cache
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.7.1
collecting ... collected 1 item

driver_test.py::test_ioworker_output_io_per_latency 
-------------------------------- live log setup --------------------------------
[2019-06-16 10:13:52.486] INFO pciaddr(19): running tests on DUT 01:00.0
-------------------------------- live log call ---------------------------------
[2019-06-16 10:13:53.069] INFO test_ioworker_output_io_per_latency(1102): {1: None, 5: None, 10: None, 20: None, 30: None, 40: None, 50: None, 60: None, 70: None, 80: None, 90: None, 95: None, 99: None, 99.5: None, 99.9: None, 99.95: None, 99.99: None}
[2019-06-16 10:14:04.624] INFO test_ioworker_output_io_per_latency(1107): {1: 169, 5: 172, 10: 172, 20: 173, 30: 174, 40: 174, 50: 175, 60: 178, 70: 182, 80: 184, 90: 185, 95: 186, 99: 195, 99.5: 201, 99.9: 235, 99.95: 309, 99.99: 626}
[2019-06-16 10:14:04.624] INFO test_ioworker_output_io_per_latency(1108): {'io_count_read': 3585466, 'io_count_write': 0, 'mseconds': 10000, 'latency_max_us': 660, 'error': 0, 'latency_average_us': 177, 'latency_distribution_grouped_unit_us': 2, 'latency_distribution_grouped': [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 103, 4, 20, 66, 104, 60, 17, 25, 53, 249, 444, 485, 497, 454, 562, 695, 647, 1041, 1173, 1624, 1541, 2083, 2925, 5249, 9123, 14598, 85304, 734858, 1033914, 232780, 74523, 141778, 481820, 564987, 101452, 25504, 17289, 8527, 5669, 5802, 6130]}
PASSED
------------------------------ live log teardown -------------------------------
[2019-06-16 10:14:04.626] INFO script(33): test duration: 11.557 sec


========================== 1 passed in 12.38 seconds ===========================
```


# FIO scripts

```
[global]
ioengine=libaio
invalidate=1
iodepth=64
time_based
direct=1
filename=/dev/nvme0n1

[read-nvme-1]
stonewall
bs=4K
rw=read
numjobs=8
runtime=10
```

# FIO data

```
[cranechu@DESKTOP-8JSHTGC pynvme]$ sudo fio read.fio 
read-nvme-1: (g=0): rw=read, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=libaio, iodepth=64
fio-3.1
Starting 1 process
Jobs: 1 (f=1): [R(1)][100.0%][r=790MiB/s,w=0KiB/s][r=202k,w=0 IOPS][eta 00m:00s]
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19250: Sun Jun 16 09:41:25 2019
   read: IOPS=202k, BW=789MiB/s (828MB/s)(7894MiB/10000msec)
    slat (nsec): min=1874, max=125868, avg=3089.57, stdev=2631.81
    clat (usec): min=23, max=1854, avg=313.09, stdev=18.46
     lat (usec): min=25, max=1879, avg=316.26, stdev=18.49
    clat percentiles (usec):
     |  1.00th=[  289],  5.00th=[  293], 10.00th=[  297], 20.00th=[  310],
     | 30.00th=[  310], 40.00th=[  314], 50.00th=[  314], 60.00th=[  314],
     | 70.00th=[  314], 80.00th=[  318], 90.00th=[  322], 95.00th=[  326],
     | 99.00th=[  355], 99.50th=[  383], 99.90th=[  494], 99.95th=[  537],
     | 99.99th=[  693]
   bw (  KiB/s): min=792560, max=811640, per=100.00%, avg=808367.21, stdev=4057.75, samples=19
   iops        : min=198140, max=202910, avg=202091.79, stdev=1014.44, samples=19
  lat (usec)   : 50=0.01%, 100=0.01%, 250=0.01%, 500=99.90%, 750=0.08%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=37.06%, sys=62.92%, ctx=104, majf=0, minf=95
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=2020830,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64

Run status group 0 (all jobs):
   READ: bw=789MiB/s (828MB/s), 789MiB/s-789MiB/s (828MB/s-828MB/s), io=7894MiB (8277MB), run=10000-10000msec

Disk stats (read/write):
  nvme0n1: ios=1998859/0, merge=0/0, ticks=27747/0, in_queue=27643, util=96.18%
```

```
read-nvme-1: (g=0): rw=read, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=libaio, iodepth=64
fio-3.1
Starting 1 process
Jobs: 1 (f=1): [R(1)][100.0%][r=805MiB/s,w=0KiB/s][r=206k,w=0 IOPS][eta 00m:00s]
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19443: Sun Jun 16 09:42:41 2019
   read: IOPS=213k, BW=833MiB/s (873MB/s)(8326MiB/10000msec)
    slat (nsec): min=1877, max=256777, avg=2928.55, stdev=1839.04
    clat (usec): min=20, max=1588, avg=296.85, stdev=28.95
     lat (usec): min=23, max=1610, avg=299.85, stdev=29.20
    clat percentiles (usec):
     |  1.00th=[  273],  5.00th=[  277], 10.00th=[  277], 20.00th=[  281],
     | 30.00th=[  281], 40.00th=[  281], 50.00th=[  289], 60.00th=[  302],
     | 70.00th=[  310], 80.00th=[  314], 90.00th=[  318], 95.00th=[  322],
     | 99.00th=[  420], 99.50th=[  441], 99.90th=[  553], 99.95th=[  660],
     | 99.99th=[ 1106]
   bw (  KiB/s): min=733904, max=898368, per=100.00%, avg=853102.74, stdev=46479.71, samples=19
   iops        : min=183476, max=224592, avg=213275.68, stdev=11619.81, samples=19
  lat (usec)   : 50=0.01%, 100=0.01%, 250=0.01%, 500=99.84%, 750=0.12%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.02%
  cpu          : usr=38.05%, sys=61.93%, ctx=32, majf=0, minf=95
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=2131382,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64

Run status group 0 (all jobs):
   READ: bw=833MiB/s (873MB/s), 833MiB/s-833MiB/s (873MB/s-873MB/s), io=8326MiB (8730MB), run=10000-10000msec

Disk stats (read/write):
  nvme0n1: ios=2108809/0, merge=0/0, ticks=29446/0, in_queue=29349, util=98.36%
```

```
read-nvme-1: (g=0): rw=read, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=libaio, iodepth=64
fio-3.1
Starting 1 process
Jobs: 1 (f=1): [R(1)][100.0%][r=846MiB/s,w=0KiB/s][r=217k,w=0 IOPS][eta 00m:00s]
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19481: Sun Jun 16 09:43:15 2019
   read: IOPS=213k, BW=833MiB/s (873MB/s)(8329MiB/10000msec)
    slat (nsec): min=1871, max=120242, avg=2924.78, stdev=1858.74
    clat (usec): min=25, max=1556, avg=296.73, stdev=36.90
     lat (usec): min=28, max=1593, avg=299.72, stdev=37.27
    clat percentiles (usec):
     |  1.00th=[  273],  5.00th=[  277], 10.00th=[  277], 20.00th=[  277],
     | 30.00th=[  281], 40.00th=[  281], 50.00th=[  293], 60.00th=[  302],
     | 70.00th=[  306], 80.00th=[  310], 90.00th=[  318], 95.00th=[  322],
     | 99.00th=[  367], 99.50th=[  424], 99.90th=[  644], 99.95th=[ 1385],
     | 99.99th=[ 1467]
   bw (  KiB/s): min=788304, max=899944, per=99.92%, avg=852267.05, stdev=37096.18, samples=19
   iops        : min=197076, max=224986, avg=213066.74, stdev=9274.09, samples=19
  lat (usec)   : 50=0.01%, 100=0.01%, 250=0.01%, 500=99.83%, 750=0.07%
  lat (usec)   : 1000=0.02%
  lat (msec)   : 2=0.07%
  cpu          : usr=38.14%, sys=61.86%, ctx=27, majf=0, minf=95
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=2132285,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64

Run status group 0 (all jobs):
   READ: bw=833MiB/s (873MB/s), 833MiB/s-833MiB/s (873MB/s-873MB/s), io=8329MiB (8734MB), run=10000-10000msec

Disk stats (read/write):
  nvme0n1: ios=2110186/0, merge=0/0, ticks=29322/0, in_queue=29250, util=98.08%
```

```
read-nvme-1: (g=0): rw=read, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=libaio, iodepth=64
...
fio-3.1
Starting 2 processes
Jobs: 2 (f=2): [R(2)][100.0%][r=1404MiB/s,w=0KiB/s][r=359k,w=0 IOPS][eta 00m:00s]
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19539: Sun Jun 16 09:44:38 2019
   read: IOPS=169k, BW=659MiB/s (691MB/s)(6595MiB/10001msec)
    slat (usec): min=2, max=1942, avg= 3.69, stdev= 2.09
    clat (usec): min=119, max=2614, avg=374.85, stdev=71.35
     lat (usec): min=125, max=2647, avg=378.62, stdev=71.95
    clat percentiles (usec):
     |  1.00th=[  314],  5.00th=[  338], 10.00th=[  347], 20.00th=[  347],
     | 30.00th=[  351], 40.00th=[  351], 50.00th=[  355], 60.00th=[  355],
     | 70.00th=[  359], 80.00th=[  363], 90.00th=[  482], 95.00th=[  486],
     | 99.00th=[  502], 99.50th=[  515], 99.90th=[  799], 99.95th=[ 1598],
     | 99.99th=[ 2540]
   bw (  KiB/s): min=488856, max=728280, per=50.02%, avg=672999.95, stdev=82871.84, samples=19
   iops        : min=122214, max=182072, avg=168249.84, stdev=20718.23, samples=19
  lat (usec)   : 250=0.01%, 500=98.82%, 750=1.04%, 1000=0.07%
  lat (msec)   : 2=0.02%, 4=0.05%
  cpu          : usr=31.61%, sys=63.41%, ctx=90238, majf=0, minf=96
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=1688198,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19540: Sun Jun 16 09:44:38 2019
   read: IOPS=168k, BW=654MiB/s (686MB/s)(6545MiB/10001msec)
    slat (usec): min=2, max=3219, avg= 3.70, stdev= 3.01
    clat (usec): min=119, max=3682, avg=377.73, stdev=75.03
     lat (usec): min=125, max=3686, avg=381.51, stdev=75.68
    clat percentiles (usec):
     |  1.00th=[  314],  5.00th=[  343], 10.00th=[  347], 20.00th=[  347],
     | 30.00th=[  351], 40.00th=[  351], 50.00th=[  355], 60.00th=[  355],
     | 70.00th=[  359], 80.00th=[  367], 90.00th=[  486], 95.00th=[  490],
     | 99.00th=[  510], 99.50th=[  529], 99.90th=[  889], 99.95th=[ 1729],
     | 99.99th=[ 2540]
   bw (  KiB/s): min=486368, max=718856, per=49.64%, avg=667762.95, stdev=82318.11, samples=19
   iops        : min=121592, max=179714, avg=166940.74, stdev=20579.53, samples=19
  lat (usec)   : 250=0.01%, 500=98.25%, 750=1.59%, 1000=0.08%
  lat (msec)   : 2=0.03%, 4=0.05%
  cpu          : usr=31.77%, sys=62.43%, ctx=98537, majf=0, minf=94
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=1675465,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64

Run status group 0 (all jobs):
   READ: bw=1314MiB/s (1378MB/s), 654MiB/s-659MiB/s (686MB/s-691MB/s), io=12.8GiB (13.8GB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=3324213/0, merge=0/0, ticks=940924/0, in_queue=943609, util=99.81%
```

```
read-nvme-1: (g=0): rw=read, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=libaio, iodepth=64
...
fio-3.1
Starting 2 processes
Jobs: 2 (f=2): [R(2)][100.0%][r=1366MiB/s,w=0KiB/s][r=350k,w=0 IOPS][eta 00m:00s]
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19718: Sun Jun 16 09:45:40 2019
   read: IOPS=162k, BW=633MiB/s (663MB/s)(6328MiB/10001msec)
    slat (nsec): min=1980, max=600941, avg=3831.28, stdev=2027.77
    clat (usec): min=103, max=2611, avg=390.60, stdev=78.40
     lat (usec): min=112, max=2629, avg=394.54, stdev=79.08
    clat percentiles (usec):
     |  1.00th=[  306],  5.00th=[  318], 10.00th=[  338], 20.00th=[  347],
     | 30.00th=[  351], 40.00th=[  355], 50.00th=[  355], 60.00th=[  359],
     | 70.00th=[  412], 80.00th=[  482], 90.00th=[  494], 95.00th=[  502],
     | 99.00th=[  537], 99.50th=[  570], 99.90th=[  775], 99.95th=[ 1188],
     | 99.99th=[ 2540]
   bw (  KiB/s): min=485656, max=724376, per=50.16%, avg=647944.05, stdev=89628.60, samples=20
   iops        : min=121414, max=181094, avg=161985.95, stdev=22407.10, samples=20
  lat (usec)   : 250=0.01%, 500=94.69%, 750=5.20%, 1000=0.04%
  lat (msec)   : 2=0.03%, 4=0.04%
  cpu          : usr=33.85%, sys=62.41%, ctx=65324, majf=0, minf=96
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=1619924,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19719: Sun Jun 16 09:45:40 2019
   read: IOPS=161k, BW=629MiB/s (659MB/s)(6289MiB/10001msec)
    slat (nsec): min=1992, max=748620, avg=3884.41, stdev=2047.57
    clat (usec): min=127, max=3436, avg=392.99, stdev=79.30
     lat (usec): min=136, max=3452, avg=396.97, stdev=80.02
    clat percentiles (usec):
     |  1.00th=[  306],  5.00th=[  318], 10.00th=[  343], 20.00th=[  347],
     | 30.00th=[  351], 40.00th=[  355], 50.00th=[  355], 60.00th=[  359],
     | 70.00th=[  424], 80.00th=[  482], 90.00th=[  494], 95.00th=[  506],
     | 99.00th=[  545], 99.50th=[  578], 99.90th=[  742], 99.95th=[ 1172],
     | 99.99th=[ 2540]
   bw (  KiB/s): min=479816, max=718712, per=49.85%, avg=643962.10, stdev=89121.45, samples=20
   iops        : min=119954, max=179678, avg=160990.50, stdev=22280.34, samples=20
  lat (usec)   : 250=0.01%, 500=92.84%, 750=7.07%, 1000=0.04%
  lat (msec)   : 2=0.02%, 4=0.04%
  cpu          : usr=33.19%, sys=63.13%, ctx=65854, majf=0, minf=94
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=1609968,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64

Run status group 0 (all jobs):
   READ: bw=1262MiB/s (1323MB/s), 629MiB/s-633MiB/s (659MB/s-663MB/s), io=12.3GiB (13.2GB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=3190719/0, merge=0/0, ticks=708151/0, in_queue=712203, util=100.00%
```

```
read-nvme-1: (g=0): rw=read, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=libaio, iodepth=64
...
fio-3.1
Starting 2 processes
Jobs: 2 (f=2): [R(2)][100.0%][r=881MiB/s,w=0KiB/s][r=225k,w=0 IOPS][eta 00m:00s]
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19780: Sun Jun 16 09:46:31 2019
   read: IOPS=126k, BW=491MiB/s (515MB/s)(4907MiB/10000msec)
    slat (nsec): min=1929, max=473046, avg=5120.44, stdev=1887.57
    clat (usec): min=25, max=2367, avg=503.47, stdev=76.08
     lat (usec): min=31, max=2398, avg=508.70, stdev=76.91
    clat percentiles (usec):
     |  1.00th=[  347],  5.00th=[  351], 10.00th=[  359], 20.00th=[  453],
     | 30.00th=[  486], 40.00th=[  502], 50.00th=[  545], 60.00th=[  553],
     | 70.00th=[  553], 80.00th=[  562], 90.00th=[  562], 95.00th=[  570],
     | 99.00th=[  578], 99.50th=[  652], 99.90th=[  832], 99.95th=[  857],
     | 99.99th=[ 1483]
   bw (  KiB/s): min=446896, max=717688, per=50.51%, avg=505253.47, stdev=80908.29, samples=19
   iops        : min=111724, max=179422, avg=126313.26, stdev=20227.14, samples=19
  lat (usec)   : 50=0.01%, 100=0.01%, 250=0.01%, 500=40.02%, 750=59.70%
  lat (usec)   : 1000=0.26%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=36.72%, sys=62.77%, ctx=9544, majf=0, minf=95
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=1256114,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19781: Sun Jun 16 09:46:31 2019
   read: IOPS=124k, BW=486MiB/s (510MB/s)(4863MiB/10000msec)
    slat (usec): min=2, max=658, avg= 5.16, stdev= 2.27
    clat (usec): min=24, max=2526, avg=508.02, stdev=80.04
     lat (usec): min=30, max=2534, avg=513.29, stdev=80.86
    clat percentiles (usec):
     |  1.00th=[  343],  5.00th=[  351], 10.00th=[  359], 20.00th=[  457],
     | 30.00th=[  486], 40.00th=[  506], 50.00th=[  545], 60.00th=[  553],
     | 70.00th=[  562], 80.00th=[  570], 90.00th=[  570], 95.00th=[  578],
     | 99.00th=[  594], 99.50th=[  635], 99.90th=[  791], 99.95th=[  840],
     | 99.99th=[ 2089]
   bw (  KiB/s): min=443840, max=718408, per=50.02%, avg=500373.05, stdev=81516.55, samples=19
   iops        : min=110960, max=179602, avg=125093.26, stdev=20379.14, samples=19
  lat (usec)   : 50=0.01%, 100=0.01%, 250=0.01%, 500=37.79%, 750=62.05%
  lat (usec)   : 1000=0.13%
  lat (msec)   : 2=0.02%, 4=0.02%
  cpu          : usr=36.20%, sys=63.35%, ctx=7749, majf=0, minf=95
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=1244883,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64

Run status group 0 (all jobs):
   READ: bw=977MiB/s (1024MB/s), 486MiB/s-491MiB/s (510MB/s-515MB/s), io=9770MiB (10.2GB), run=10000-10000msec

Disk stats (read/write):
  nvme0n1: ios=2476596/0, merge=0/0, ticks=131251/0, in_queue=131773, util=99.98%
```

```
read-nvme-1: (g=0): rw=read, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=libaio, iodepth=64
...
fio-3.1
Starting 4 processes
Jobs: 4 (f=4): [R(4)][100.0%][r=1345MiB/s,w=0KiB/s][r=344k,w=0 IOPS][eta 00m:00s]
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19823: Sun Jun 16 09:47:13 2019
   read: IOPS=89.5k, BW=350MiB/s (367MB/s)(3496MiB/10000msec)
    slat (usec): min=2, max=711, avg= 4.51, stdev= 2.73
    clat (usec): min=26, max=2844, avg=709.51, stdev=68.98
     lat (usec): min=37, max=2879, avg=714.19, stdev=69.51
    clat percentiles (usec):
     |  1.00th=[  529],  5.00th=[  685], 10.00th=[  701], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  709], 50.00th=[  709], 60.00th=[  709],
     | 70.00th=[  709], 80.00th=[  717], 90.00th=[  717], 95.00th=[  750],
     | 99.00th=[  840], 99.50th=[  881], 99.90th=[ 1532], 99.95th=[ 2474],
     | 99.99th=[ 2671]
   bw (  KiB/s): min=341290, max=367864, per=25.23%, avg=359842.63, stdev=5258.63, samples=19
   iops        : min=85322, max=91966, avg=89960.63, stdev=1314.79, samples=19
  lat (usec)   : 50=0.01%, 100=0.01%, 250=0.01%, 500=0.28%, 750=94.76%
  lat (usec)   : 1000=4.64%
  lat (msec)   : 2=0.21%, 4=0.09%
  cpu          : usr=28.09%, sys=48.11%, ctx=426174, majf=0, minf=96
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=895042,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19824: Sun Jun 16 09:47:13 2019
   read: IOPS=88.9k, BW=347MiB/s (364MB/s)(3475MiB/10000msec)
    slat (usec): min=2, max=698, avg= 4.53, stdev= 3.00
    clat (usec): min=36, max=2892, avg=713.95, stdev=76.36
     lat (usec): min=45, max=2928, avg=718.65, stdev=76.85
    clat percentiles (usec):
     |  1.00th=[  611],  5.00th=[  693], 10.00th=[  701], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  709], 50.00th=[  709], 60.00th=[  709],
     | 70.00th=[  709], 80.00th=[  717], 90.00th=[  717], 95.00th=[  758],
     | 99.00th=[  979], 99.50th=[ 1074], 99.90th=[ 2040], 99.95th=[ 2606],
     | 99.99th=[ 2704]
   bw (  KiB/s): min=341659, max=360936, per=25.07%, avg=357534.89, stdev=4634.25, samples=19
   iops        : min=85414, max=90234, avg=89383.68, stdev=1158.71, samples=19
  lat (usec)   : 50=0.01%, 100=0.01%, 250=0.01%, 500=0.29%, 750=94.13%
  lat (usec)   : 1000=4.62%
  lat (msec)   : 2=0.85%, 4=0.10%
  cpu          : usr=28.25%, sys=47.46%, ctx=438379, majf=0, minf=94
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=889489,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19825: Sun Jun 16 09:47:13 2019
   read: IOPS=89.1k, BW=348MiB/s (365MB/s)(3479MiB/10000msec)
    slat (usec): min=2, max=1034, avg= 4.52, stdev= 3.83
    clat (usec): min=25, max=13081, avg=712.94, stdev=129.71
     lat (usec): min=35, max=13086, avg=717.62, stdev=130.04
    clat percentiles (usec):
     |  1.00th=[  529],  5.00th=[  685], 10.00th=[  701], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  701], 50.00th=[  709], 60.00th=[  709],
     | 70.00th=[  709], 80.00th=[  717], 90.00th=[  717], 95.00th=[  766],
     | 99.00th=[  840], 99.50th=[ 1057], 99.90th=[ 2147], 99.95th=[ 2540],
     | 99.99th=[ 2868]
   bw (  KiB/s): min=342020, max=368112, per=25.13%, avg=358468.42, stdev=5557.27, samples=19
   iops        : min=85505, max=92028, avg=89617.11, stdev=1389.32, samples=19
  lat (usec)   : 50=0.01%, 100=0.01%, 250=0.05%, 500=0.28%, 750=93.42%
  lat (usec)   : 1000=5.67%
  lat (msec)   : 2=0.46%, 4=0.10%, 20=0.01%
  cpu          : usr=27.68%, sys=48.00%, ctx=449563, majf=0, minf=94
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=890736,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19826: Sun Jun 16 09:47:13 2019
   read: IOPS=89.1k, BW=348MiB/s (365MB/s)(3479MiB/10000msec)
    slat (usec): min=2, max=2172, avg= 4.53, stdev= 4.21
    clat (usec): min=33, max=2948, avg=713.11, stdev=82.08
     lat (usec): min=39, max=2951, avg=717.80, stdev=82.60
    clat percentiles (usec):
     |  1.00th=[  553],  5.00th=[  693], 10.00th=[  701], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  709], 50.00th=[  709], 60.00th=[  709],
     | 70.00th=[  709], 80.00th=[  717], 90.00th=[  717], 95.00th=[  758],
     | 99.00th=[  848], 99.50th=[ 1057], 99.90th=[ 2474], 99.95th=[ 2540],
     | 99.99th=[ 2835]
   bw (  KiB/s): min=342228, max=366000, per=25.10%, avg=358047.79, stdev=4982.49, samples=19
   iops        : min=85557, max=91500, avg=89511.95, stdev=1245.62, samples=19
  lat (usec)   : 50=0.01%, 100=0.01%, 250=0.01%, 500=0.25%, 750=94.52%
  lat (usec)   : 1000=4.47%
  lat (msec)   : 2=0.61%, 4=0.13%
  cpu          : usr=27.74%, sys=47.94%, ctx=451119, majf=0, minf=96
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=890534,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64

Run status group 0 (all jobs):
   READ: bw=1393MiB/s (1461MB/s), 347MiB/s-350MiB/s (364MB/s-367MB/s), io=13.6GiB (14.6GB), run=10000-10000msec

Disk stats (read/write):
  nvme0n1: ios=3531969/0, merge=0/0, ticks=2355539/0, in_queue=2370106, util=99.57%
```

```
read-nvme-1: (g=0): rw=read, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=libaio, iodepth=64
...
fio-3.1
Starting 4 processes
Jobs: 4 (f=4): [R(4)][100.0%][r=1062MiB/s,w=0KiB/s][r=272k,w=0 IOPS][eta 00m:00s]
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19848: Sun Jun 16 09:47:46 2019
   read: IOPS=86.1k, BW=337MiB/s (353MB/s)(3365MiB/10000msec)
    slat (usec): min=2, max=1298, avg= 5.17, stdev= 4.62
    clat (usec): min=23, max=2661, avg=736.60, stdev=137.96
     lat (usec): min=37, max=2680, avg=741.96, stdev=138.81
    clat percentiles (usec):
     |  1.00th=[  510],  5.00th=[  529], 10.00th=[  570], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  709], 50.00th=[  709], 60.00th=[  709],
     | 70.00th=[  717], 80.00th=[  799], 90.00th=[  914], 95.00th=[  963],
     | 99.00th=[ 1090], 99.50th=[ 1172], 99.90th=[ 2089], 99.95th=[ 2507],
     | 99.99th=[ 2638]
   bw (  KiB/s): min=273240, max=395648, per=25.43%, avg=348553.63, stdev=32329.20, samples=19
   iops        : min=68310, max=98912, avg=87138.37, stdev=8082.28, samples=19
  lat (usec)   : 50=0.01%, 100=0.04%, 250=0.15%, 500=0.63%, 750=76.14%
  lat (usec)   : 1000=18.61%
  lat (msec)   : 2=4.31%, 4=0.12%
  cpu          : usr=29.55%, sys=50.14%, ctx=313859, majf=0, minf=96
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=861456,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19849: Sun Jun 16 09:47:46 2019
   read: IOPS=85.5k, BW=334MiB/s (350MB/s)(3341MiB/10000msec)
    slat (usec): min=2, max=1320, avg= 5.14, stdev= 3.79
    clat (usec): min=19, max=2848, avg=742.03, stdev=141.18
     lat (usec): min=29, max=2852, avg=747.35, stdev=142.03
    clat percentiles (usec):
     |  1.00th=[  506],  5.00th=[  529], 10.00th=[  652], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  709], 50.00th=[  709], 60.00th=[  717],
     | 70.00th=[  717], 80.00th=[  807], 90.00th=[  930], 95.00th=[  996],
     | 99.00th=[ 1090], 99.50th=[ 1156], 99.90th=[ 1991], 99.95th=[ 2474],
     | 99.99th=[ 2573]
   bw (  KiB/s): min=266088, max=396888, per=25.22%, avg=345764.05, stdev=33377.64, samples=19
   iops        : min=66522, max=99222, avg=86441.00, stdev=8344.42, samples=19
  lat (usec)   : 20=0.01%, 50=0.01%, 100=0.05%, 250=0.25%, 500=0.61%
  lat (usec)   : 750=75.51%, 1000=18.63%
  lat (msec)   : 2=4.87%, 4=0.10%
  cpu          : usr=30.75%, sys=48.03%, ctx=328473, majf=0, minf=94
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=855252,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19850: Sun Jun 16 09:47:46 2019
   read: IOPS=86.7k, BW=339MiB/s (355MB/s)(3386MiB/10000msec)
    slat (usec): min=2, max=904, avg= 5.15, stdev= 3.54
    clat (usec): min=20, max=2679, avg=731.98, stdev=134.87
     lat (usec): min=30, max=2703, avg=737.32, stdev=135.68
    clat percentiles (usec):
     |  1.00th=[  486],  5.00th=[  529], 10.00th=[  545], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  709], 50.00th=[  709], 60.00th=[  709],
     | 70.00th=[  717], 80.00th=[  799], 90.00th=[  914], 95.00th=[  930],
     | 99.00th=[ 1074], 99.50th=[ 1123], 99.90th=[ 1975], 99.95th=[ 2474],
     | 99.99th=[ 2606]
   bw (  KiB/s): min=275376, max=394944, per=25.58%, avg=350632.63, stdev=31303.27, samples=19
   iops        : min=68844, max=98736, avg=87658.05, stdev=7825.76, samples=19
  lat (usec)   : 50=0.01%, 100=0.06%, 250=0.24%, 500=0.81%, 750=76.41%
  lat (usec)   : 1000=18.59%
  lat (msec)   : 2=3.80%, 4=0.09%
  cpu          : usr=30.24%, sys=49.79%, ctx=325015, majf=0, minf=94
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=866882,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19851: Sun Jun 16 09:47:46 2019
   read: IOPS=84.3k, BW=329MiB/s (345MB/s)(3294MiB/10000msec)
    slat (usec): min=2, max=14182, avg= 5.15, stdev=16.19
    clat (usec): min=19, max=14880, avg=752.63, stdev=195.13
     lat (usec): min=29, max=14884, avg=757.97, stdev=196.38
    clat percentiles (usec):
     |  1.00th=[  510],  5.00th=[  537], 10.00th=[  685], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  709], 50.00th=[  709], 60.00th=[  717],
     | 70.00th=[  717], 80.00th=[  848], 90.00th=[  938], 95.00th=[ 1057],
     | 99.00th=[ 1090], 99.50th=[ 1188], 99.90th=[ 2507], 99.95th=[ 2868],
     | 99.99th=[ 4359]
   bw (  KiB/s): min=272192, max=381520, per=24.90%, avg=341283.89, stdev=28698.25, samples=19
   iops        : min=68048, max=95380, avg=85320.84, stdev=7174.48, samples=19
  lat (usec)   : 20=0.01%, 50=0.01%, 100=0.07%, 250=0.24%, 500=0.55%
  lat (usec)   : 750=72.95%, 1000=20.10%
  lat (msec)   : 2=5.94%, 4=0.15%, 10=0.01%, 20=0.01%
  cpu          : usr=29.05%, sys=48.51%, ctx=333177, majf=0, minf=96
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=843281,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64

Run status group 0 (all jobs):
   READ: bw=1339MiB/s (1404MB/s), 329MiB/s-339MiB/s (345MB/s-355MB/s), io=13.1GiB (14.0GB), run=10000-10000msec

Disk stats (read/write):
  nvme0n1: ios=3397403/0, merge=0/0, ticks=1928031/0, in_queue=1944493, util=100.00%
```

```
read-nvme-1: (g=0): rw=read, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=libaio, iodepth=64
...
fio-3.1
Starting 4 processes
Jobs: 4 (f=4): [R(4)][100.0%][r=1062MiB/s,w=0KiB/s][r=272k,w=0 IOPS][eta 00m:00s]
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19848: Sun Jun 16 09:47:46 2019
   read: IOPS=86.1k, BW=337MiB/s (353MB/s)(3365MiB/10000msec)
    slat (usec): min=2, max=1298, avg= 5.17, stdev= 4.62
    clat (usec): min=23, max=2661, avg=736.60, stdev=137.96
     lat (usec): min=37, max=2680, avg=741.96, stdev=138.81
    clat percentiles (usec):
     |  1.00th=[  510],  5.00th=[  529], 10.00th=[  570], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  709], 50.00th=[  709], 60.00th=[  709],
     | 70.00th=[  717], 80.00th=[  799], 90.00th=[  914], 95.00th=[  963],
     | 99.00th=[ 1090], 99.50th=[ 1172], 99.90th=[ 2089], 99.95th=[ 2507],
     | 99.99th=[ 2638]
   bw (  KiB/s): min=273240, max=395648, per=25.43%, avg=348553.63, stdev=32329.20, samples=19
   iops        : min=68310, max=98912, avg=87138.37, stdev=8082.28, samples=19
  lat (usec)   : 50=0.01%, 100=0.04%, 250=0.15%, 500=0.63%, 750=76.14%
  lat (usec)   : 1000=18.61%
  lat (msec)   : 2=4.31%, 4=0.12%
  cpu          : usr=29.55%, sys=50.14%, ctx=313859, majf=0, minf=96
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=861456,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19849: Sun Jun 16 09:47:46 2019
   read: IOPS=85.5k, BW=334MiB/s (350MB/s)(3341MiB/10000msec)
    slat (usec): min=2, max=1320, avg= 5.14, stdev= 3.79
    clat (usec): min=19, max=2848, avg=742.03, stdev=141.18
     lat (usec): min=29, max=2852, avg=747.35, stdev=142.03
    clat percentiles (usec):
     |  1.00th=[  506],  5.00th=[  529], 10.00th=[  652], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  709], 50.00th=[  709], 60.00th=[  717],
     | 70.00th=[  717], 80.00th=[  807], 90.00th=[  930], 95.00th=[  996],
     | 99.00th=[ 1090], 99.50th=[ 1156], 99.90th=[ 1991], 99.95th=[ 2474],
     | 99.99th=[ 2573]
   bw (  KiB/s): min=266088, max=396888, per=25.22%, avg=345764.05, stdev=33377.64, samples=19
   iops        : min=66522, max=99222, avg=86441.00, stdev=8344.42, samples=19
  lat (usec)   : 20=0.01%, 50=0.01%, 100=0.05%, 250=0.25%, 500=0.61%
  lat (usec)   : 750=75.51%, 1000=18.63%
  lat (msec)   : 2=4.87%, 4=0.10%
  cpu          : usr=30.75%, sys=48.03%, ctx=328473, majf=0, minf=94
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=855252,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19850: Sun Jun 16 09:47:46 2019
   read: IOPS=86.7k, BW=339MiB/s (355MB/s)(3386MiB/10000msec)
    slat (usec): min=2, max=904, avg= 5.15, stdev= 3.54
    clat (usec): min=20, max=2679, avg=731.98, stdev=134.87
     lat (usec): min=30, max=2703, avg=737.32, stdev=135.68
    clat percentiles (usec):
     |  1.00th=[  486],  5.00th=[  529], 10.00th=[  545], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  709], 50.00th=[  709], 60.00th=[  709],
     | 70.00th=[  717], 80.00th=[  799], 90.00th=[  914], 95.00th=[  930],
     | 99.00th=[ 1074], 99.50th=[ 1123], 99.90th=[ 1975], 99.95th=[ 2474],
     | 99.99th=[ 2606]
   bw (  KiB/s): min=275376, max=394944, per=25.58%, avg=350632.63, stdev=31303.27, samples=19
   iops        : min=68844, max=98736, avg=87658.05, stdev=7825.76, samples=19
  lat (usec)   : 50=0.01%, 100=0.06%, 250=0.24%, 500=0.81%, 750=76.41%
  lat (usec)   : 1000=18.59%
  lat (msec)   : 2=3.80%, 4=0.09%
  cpu          : usr=30.24%, sys=49.79%, ctx=325015, majf=0, minf=94
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=866882,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19851: Sun Jun 16 09:47:46 2019
   read: IOPS=84.3k, BW=329MiB/s (345MB/s)(3294MiB/10000msec)
    slat (usec): min=2, max=14182, avg= 5.15, stdev=16.19
    clat (usec): min=19, max=14880, avg=752.63, stdev=195.13
     lat (usec): min=29, max=14884, avg=757.97, stdev=196.38
    clat percentiles (usec):
     |  1.00th=[  510],  5.00th=[  537], 10.00th=[  685], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  709], 50.00th=[  709], 60.00th=[  717],
     | 70.00th=[  717], 80.00th=[  848], 90.00th=[  938], 95.00th=[ 1057],
     | 99.00th=[ 1090], 99.50th=[ 1188], 99.90th=[ 2507], 99.95th=[ 2868],
     | 99.99th=[ 4359]
   bw (  KiB/s): min=272192, max=381520, per=24.90%, avg=341283.89, stdev=28698.25, samples=19
   iops        : min=68048, max=95380, avg=85320.84, stdev=7174.48, samples=19
  lat (usec)   : 20=0.01%, 50=0.01%, 100=0.07%, 250=0.24%, 500=0.55%
  lat (usec)   : 750=72.95%, 1000=20.10%
  lat (msec)   : 2=5.94%, 4=0.15%, 10=0.01%, 20=0.01%
  cpu          : usr=29.05%, sys=48.51%, ctx=333177, majf=0, minf=96
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=843281,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64

Run status group 0 (all jobs):
   READ: bw=1339MiB/s (1404MB/s), 329MiB/s-339MiB/s (345MB/s-355MB/s), io=13.1GiB (14.0GB), run=10000-10000msec

Disk stats (read/write):
  nvme0n1: ios=3397403/0, merge=0/0, ticks=1928031/0, in_queue=1944493, util=100.00%
[cranechu@DESKTOP-8JSHTGC pynvme]$ sudo fio read.fio 
[cranechu@DESKTOP-8JSHTGC pynvme]$ sudo fio read.fio 
read-nvme-1: (g=0): rw=read, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=libaio, iodepth=64
...
fio-3.1
Starting 4 processes
Jobs: 4 (f=4): [R(4)][100.0%][r=1383MiB/s,w=0KiB/s][r=354k,w=0 IOPS][eta 00m:00s]
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19884: Sun Jun 16 09:48:31 2019
   read: IOPS=91.2k, BW=356MiB/s (373MB/s)(3561MiB/10000msec)
    slat (usec): min=2, max=753, avg= 4.48, stdev= 3.71
    clat (usec): min=32, max=2626, avg=696.64, stdev=96.88
     lat (usec): min=38, max=2633, avg=701.28, stdev=97.19
    clat percentiles (usec):
     |  1.00th=[  515],  5.00th=[  529], 10.00th=[  578], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  701], 50.00th=[  709], 60.00th=[  709],
     | 70.00th=[  709], 80.00th=[  717], 90.00th=[  717], 95.00th=[  742],
     | 99.00th=[ 1057], 99.50th=[ 1074], 99.90th=[ 2089], 99.95th=[ 2474],
     | 99.99th=[ 2540]
   bw (  KiB/s): min=348016, max=400600, per=25.57%, avg=365898.95, stdev=11862.42, samples=19
   iops        : min=87004, max=100150, avg=91474.74, stdev=2965.61, samples=19
  lat (usec)   : 50=0.01%, 100=0.01%, 250=0.06%, 500=0.49%, 750=95.08%
  lat (usec)   : 1000=3.06%
  lat (msec)   : 2=1.19%, 4=0.11%
  cpu          : usr=28.20%, sys=47.67%, ctx=436422, majf=0, minf=96
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=911555,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19885: Sun Jun 16 09:48:31 2019
   read: IOPS=87.6k, BW=342MiB/s (359MB/s)(3421MiB/10001msec)
    slat (usec): min=2, max=1790, avg= 4.45, stdev= 3.57
    clat (usec): min=42, max=2699, avg=725.33, stdev=114.27
     lat (usec): min=49, max=2704, avg=729.94, stdev=114.41
    clat percentiles (usec):
     |  1.00th=[  523],  5.00th=[  685], 10.00th=[  693], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  701], 50.00th=[  709], 60.00th=[  709],
     | 70.00th=[  709], 80.00th=[  717], 90.00th=[  734], 95.00th=[ 1057],
     | 99.00th=[ 1090], 99.50th=[ 1172], 99.90th=[ 1975], 99.95th=[ 2442],
     | 99.99th=[ 2507]
   bw (  KiB/s): min=317424, max=370296, per=24.52%, avg=350848.42, stdev=14851.02, samples=19
   iops        : min=79356, max=92574, avg=87712.11, stdev=3712.75, samples=19
  lat (usec)   : 50=0.01%, 100=0.05%, 250=0.20%, 500=0.48%, 750=90.75%
  lat (usec)   : 1000=2.85%
  lat (msec)   : 2=5.59%, 4=0.09%
  cpu          : usr=27.06%, sys=45.96%, ctx=428562, majf=0, minf=95
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=875789,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19886: Sun Jun 16 09:48:31 2019
   read: IOPS=90.0k, BW=355MiB/s (373MB/s)(3555MiB/10001msec)
    slat (usec): min=2, max=907, avg= 4.46, stdev= 3.46
    clat (usec): min=33, max=2793, avg=697.85, stdev=96.38
     lat (usec): min=44, max=2797, avg=702.46, stdev=96.59
    clat percentiles (usec):
     |  1.00th=[  515],  5.00th=[  529], 10.00th=[  619], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  701], 50.00th=[  709], 60.00th=[  709],
     | 70.00th=[  709], 80.00th=[  717], 90.00th=[  717], 95.00th=[  734],
     | 99.00th=[ 1074], 99.50th=[ 1074], 99.90th=[ 2057], 99.95th=[ 2442],
     | 99.99th=[ 2573]
   bw (  KiB/s): min=345000, max=411072, per=25.52%, avg=365169.26, stdev=16040.11, samples=19
   iops        : min=86250, max=102766, avg=91292.21, stdev=4009.71, samples=19
  lat (usec)   : 50=0.01%, 100=0.02%, 250=0.08%, 500=0.48%, 750=95.11%
  lat (usec)   : 1000=2.79%
  lat (msec)   : 2=1.41%, 4=0.10%
  cpu          : usr=28.02%, sys=47.55%, ctx=442521, majf=0, minf=93
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=910018,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64
read-nvme-1: (groupid=0, jobs=1): err= 0: pid=19887: Sun Jun 16 09:48:31 2019
   read: IOPS=88.0k, BW=344MiB/s (361MB/s)(3439MiB/10001msec)
    slat (usec): min=2, max=1006, avg= 4.47, stdev= 3.51
    clat (usec): min=34, max=2768, avg=721.49, stdev=112.83
     lat (usec): min=39, max=2770, avg=726.13, stdev=112.99
    clat percentiles (usec):
     |  1.00th=[  510],  5.00th=[  676], 10.00th=[  693], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  709], 50.00th=[  709], 60.00th=[  709],
     | 70.00th=[  709], 80.00th=[  717], 90.00th=[  734], 95.00th=[ 1037],
     | 99.00th=[ 1090], 99.50th=[ 1139], 99.90th=[ 2040], 99.95th=[ 2409],
     | 99.99th=[ 2638]
   bw (  KiB/s): min=309080, max=374584, per=24.65%, avg=352794.11, stdev=13285.34, samples=19
   iops        : min=77270, max=93646, avg=88198.53, stdev=3321.33, samples=19
  lat (usec)   : 50=0.01%, 100=0.06%, 250=0.23%, 500=0.59%, 750=91.04%
  lat (usec)   : 1000=2.95%
  lat (msec)   : 2=5.03%, 4=0.11%
  cpu          : usr=27.30%, sys=46.14%, ctx=424644, majf=0, minf=96
  IO depths    : 1=0.1%, 2=0.1%, 4=0.1%, 8=0.1%, 16=0.1%, 32=0.1%, >=64=100.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.1%, >=64=0.0%
     issued rwt: total=880393,0,0, short=0,0,0, dropped=0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=64

Run status group 0 (all jobs):
   READ: bw=1397MiB/s (1465MB/s), 342MiB/s-356MiB/s (359MB/s-373MB/s), io=13.6GiB (14.7GB), run=10000-10001msec

Disk stats (read/write):
  nvme0n1: ios=3541993/0, merge=0/0, ticks=2414631/0, in_queue=2435901, util=99.71%
```

