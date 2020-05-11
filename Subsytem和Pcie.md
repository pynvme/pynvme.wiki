pynvme通过Subsystem和Pcie类，提供power和reset方面的操作。Pcie类也可以读写PCIe设备的配置空间。

```python
def test_power_and_reset(nvme0, nvme0n1, subsystem, pcie):
    pcie.aspm = 2              # ASPM L1
    pcie.power_state = 3       # PCI PM D3hot
    pcie.aspm = 0
    pcie.power_state = 0
    
    nvme0.reset()              # controller reset: CC.EN
    nvme0.getfeatures(7).waitdone()

    pcie.reset()               # PCIe reset: hot reset, TS1, TS2
    nvme0.reset()              # reset controller after pcie reset
    nvme0.getfeatures(7).waitdone()

    subsystem.reset()          # NVMe subsystem reset: NSSR
    nvme0.reset()              # controller reset: CC.EN
    nvme0.getfeatures(7).waitdone()

    subsystem.power_cycle(10)  # power cycle NVMe device: cold reset
    nvme0.reset()              # controller reset: CC.EN
    nvme0.getfeatures(7).waitdone()            

    with nvme0n1.ioworker(io_size=8, time=100), \
         nvme0n1.ioworker(io_size=8, time=100), \
         nvme0n1.ioworker(io_size=8, time=100):
        time.sleep(5)
        subsystem.power_cycle(10)
        nvme0.reset()
    nvme0.getfeatures(7).waitdone()            
```


```shell
laptop:~/pynvme▶ sudo python3 -m pytest scripts/cookbook.py::test_power_and_reset --pciaddr=3d:00.0 -s
================================= test session starts =================================
platform linux -- Python 3.8.2, pytest-5.4.1, py-1.8.1, pluggy-0.13.1
rootdir: /home/cranechu/pynvme, inifile: pytest.ini
plugins: cov-2.8.1
collected 1 item                                                                      

scripts/cookbook.py::test_power_and_reset 
----------------------------------- live log setup ------------------------------------
[2020-05-11 14:24:54.045] INFO pciaddr(55): running tests on DUT 3d:00.0
[2020-05-11 14:24:54.056035] INFO driver.c(633) probe_cb: Attaching to NVMe Controller at 0000:3d:00.0
[2020-05-11 14:24:54.056562] INFO intr_mgt.c(174) msix_intc_init: vector_num 19
[2020-05-11 14:24:54.073] INFO script(68): setup random seed: 0x67b3f950
[2020-05-11 14:24:55.007272] INFO driver.c(633) probe_cb: Attaching to NVMe Controller at 0000:3d:00.0
[2020-05-11 14:24:55.007616] INFO intr_mgt.c(174) msix_intc_init: vector_num 19
[2020-05-11 14:25:01.974369] ERROR nvme_ctrlr.c(830) nvme_ctrlr_disable: get_cc() failed
[2020-05-11 14:25:01.982110] INFO driver.c(633) probe_cb: Attaching to NVMe Controller at 0000:3d:00.0
[2020-05-11 14:25:01.982404] INFO intr_mgt.c(174) msix_intc_init: vector_num 19
[2020-05-11 14:25:02.093385] INFO driver.c(633) probe_cb: Attaching to NVMe Controller at 0000:3d:00.0
[2020-05-11 14:25:02.093720] INFO intr_mgt.c(174) msix_intc_init: vector_num 19
[2020-05-11 14:25:06.125423] ERROR nvme_ctrlr.c(830) nvme_ctrlr_disable: get_cc() failed
[2020-05-11 14:25:06.133030] INFO driver.c(633) probe_cb: Attaching to NVMe Controller at 0000:3d:00.0
[2020-05-11 14:25:06.133320] INFO intr_mgt.c(174) msix_intc_init: vector_num 19
[2020-05-11 14:25:06.244215] INFO driver.c(633) probe_cb: Attaching to NVMe Controller at 0000:3d:00.0
[2020-05-11 14:25:06.244537] INFO intr_mgt.c(174) msix_intc_init: vector_num 19
------------------------------------ live log call ------------------------------------
[2020-05-11 14:25:06.312] INFO test_power_and_reset(100): power off nvme device for 10 seconds
[2020-05-11 14:25:22.342] INFO test_power_and_reset(100): power is back
[2020-05-11 14:25:22.364906] INFO driver.c(633) probe_cb: Attaching to NVMe Controller at 0000:3d:00.0
[2020-05-11 14:25:22.365269] INFO intr_mgt.c(174) msix_intc_init: vector_num 19
[2020-05-11 14:25:22.478215] INFO driver.c(633) probe_cb: Attaching to NVMe Controller at 0000:3d:00.0
[2020-05-11 14:25:22.478574] INFO intr_mgt.c(174) msix_intc_init: vector_num 19
/usr/lib64/python3.8/multiprocessing/process.py:108: UserWarning: drive timeout: qpair: 0, cid: 95
  self._target(*self._args, **self._kwargs)
nvme.QpairDeletionError
Exception ignored in: 'nvme.Qpair.__dealloc__'
Traceback (most recent call last):
  File "/usr/lib64/python3.8/multiprocessing/process.py", line 108, in run
    self._target(*self._args, **self._kwargs)
nvme.QpairDeletionError: 
/usr/lib64/python3.8/multiprocessing/process.py:108: UserWarning: drive timeout: qpair: 0, cid: 90
  self._target(*self._args, **self._kwargs)
nvme.QpairDeletionError
Exception ignored in: 'nvme.Qpair.__dealloc__'
Traceback (most recent call last):
  File "/usr/lib64/python3.8/multiprocessing/process.py", line 108, in run
    self._target(*self._args, **self._kwargs)
nvme.QpairDeletionError: 
/usr/lib64/python3.8/multiprocessing/process.py:108: UserWarning: drive timeout: qpair: 0, cid: 89
  self._target(*self._args, **self._kwargs)
nvme.QpairDeletionError
Exception ignored in: 'nvme.Qpair.__dealloc__'
Traceback (most recent call last):
  File "/usr/lib64/python3.8/multiprocessing/process.py", line 108, in run
    self._target(*self._args, **self._kwargs)
nvme.QpairDeletionError: 
[2020-05-11 14:25:31.863] INFO test_power_and_reset(108): power off nvme device for 10 seconds
[2020-05-11 14:25:47.292] INFO test_power_and_reset(108): power is back
[2020-05-11 14:25:47.303750] INFO driver.c(633) probe_cb: Attaching to NVMe Controller at 0000:3d:00.0
[2020-05-11 14:25:47.304071] INFO intr_mgt.c(174) msix_intc_init: vector_num 19
[2020-05-11 14:25:47.421666] INFO driver.c(633) probe_cb: Attaching to NVMe Controller at 0000:3d:00.0
[2020-05-11 14:25:47.422280] INFO intr_mgt.c(174) msix_intc_init: vector_num 19
PASSED
---------------------------------- live log teardown ----------------------------------
[2020-05-11 14:25:47.474] INFO script(70): test duration: 53.401 sec


================================= 1 passed in 54.27s ==================================
```