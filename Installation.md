### Prereqs
- AutoRoute (GDAL Branch). See: https://github.com/erdc-cm/AutoRoute/tree/cgdal
- RAPIDpy. See: https://github.com/erdc-cm/RAPIDpy
- (Optional) HTCondor & condorpy. See: https://github.com/erdc-cm/spt_ecmwf_autorapid_process

##Installation
```
$ git clone https://github.com/erdc-cm/AutoRoutePy.git
$ cd AutoRoutePy
$ git submodule init
$ git submodule update
```
To install:
```
python setup.py install
```
To develop:
```
python setup.py develop
```
