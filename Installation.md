### Prereqs
- AutoRoute (GDAL Branch). See: https://github.com/erdc-cm/AutoRoute/tree/cgdal
- RAPIDpy. See: https://github.com/erdc-cm/RAPIDpy
- (Optional) HTCondor & condorpy. See: https://github.com/erdc-cm/spt_ecmwf_autorapid_process

##Installation
###PART 1: Install AutoRoute
See: https://github.com/erdc-cm/AutoRoute/tree/cgdal 
###PART 2: Install python dependencies
See: https://github.com/erdc-cm/RAPIDpy/wiki/Installation#step-2-install-python-packages

Additional packages you may need if you used Anaconda/Miniconda:
```
$ conda install --yes cryptography
$ conda install --yes -c https://conda.anaconda.org/ioos optcomplete
```
###PART 3: Install AutoRoutePy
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
