May be specific for EIGER X 9M (at BL32XU, SPring-8)..

## Changing ROI mode

EIGER 9M (and 16M) have function to use 4M ROI. To enable 4M ROI,
```python
import eigerclient
e = eigerclient.DEigerClient(host=eiger_host)
e.setDetectorConfig("roi_mode", "4M")
```
The beam center coordinate is not automatically shifted. Need to subtract 511 (one panel plus gap) from beam center y (slow). To disable ROI mode, call `e.setDetectorConfig("roi_mode", "disabled")`.


## Updating pixel mask
Reference: [EIGER User Manual](https://www.dectris.com/support/manuals-docs/eiger-r-for-laboratory/eiger-r-4m?file=files/content/docs/support/manuals_and_documentation/EIGER/detector_manual/UserManual_EIGER.pdf)

We updated pixel\_mask when hot pixels were accidentally made (by very intense X-ray).

### Get current pixel\_mask
```python
import eigerclient
import numpy
from base64 import b64decode
e = eigerclient.DEigerClient(host=eiger_host)
tmp = e.detectorConfig("pixel_mask")
pm = numpy.fromstring(b64decode(tmp["value"]["data"]), dtype=tmp["value"]["type"]).reshape(tmp["value"]["shape"])
```
This `pm` is pixel\_mask which is equivalent to what is stored in master.h5:
```python
import h5py
h = h5py.File("foo_master.h5", "r")
pm_in_h5 = h["/entry/instrument/detector/detectorSpecific/pixel_mask"][:]
print numpy.all(pm==pm_in_h5) # True
```

### Update pixel\_mask
```python
import eigerclient
from base64 import b64encode
e = eigerclient.DEigerClient(host=eiger_host)

pm = ... # Prepare somehow

new_conf = {
'__darray__': (1,0,0),
'type': pm.dtype.str,
'shape': pm.shape,
'filters': ['base64'],
'data': b64encode(pm.data) }

e.setDetectorConfig("pixel_mask", new_conf)
```
After this, pixel\_mask is kept on EIGER system. It was kept after rebooting DCU. Probably firmware update will revert this.

## Downloading DCU logs
May be helpful when reporting issues to DECTRIS.
```sh
#!/bin/sh
host= # give address of EIGER DCU
wd=eiger_logs_`date "+%y%m%d_%H%M%S"`
mkdir $wd
cd $wd

wget -i - <<+
http://$host/logs/filewriter_api.log
http://$host/logs/monitor_api.log
http://$host/logs/rest_api.log
http://$host/logs/rest_documentation.log
http://$host/logs/stream_api.log
http://$host/logs/sysctrl.log
+
```