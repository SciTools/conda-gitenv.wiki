Concepts
=======

 * Miniconda
 * Environments
 * Channels
 * Distributions
   * Relocatability
 * conda build

Miniconda
=========
We start by installing conda. Conda is a package manager, but in order to use the package manager, we need to install it! Miniconda is the simplest route: http://conda.pydata.org/miniconda.html. For Linux and OSX, miniconda is a self-extracting tarball which contains a version of conda that can be used to bootstrap its own installation.

Once conda is installed, we can find out some information about this conda:

```
conda info                  
Current conda install:

             platform : linux-64
        conda version : 3.18.3
  conda-build version : not installed
       python version : 2.7.10.final.0
     requests version : 2.8.1
     root environment : /var/tmp/miniconda  (writable)
  default environment : /var/tmp/miniconda
     envs directories : /var/tmp/miniconda/envs
        package cache : /var/tmp/miniconda/pkgs
         channel URLs : https://repo.continuum.io/pkgs/free/linux-64/
                        https://repo.continuum.io/pkgs/free/noarch/
                        https://repo.continuum.io/pkgs/pro/linux-64/
                        https://repo.continuum.io/pkgs/pro/noarch/
          config file : None
    is foreign system : False
```

And we can list all of the packages that are already installed 

```
conda list
# packages in environment at /var/tmp/miniconda:
#
conda                     3.18.3                   py27_0  
conda-env                 2.4.4                    py27_0  
openssl                   1.0.2d                        0  
pycosat                   0.6.1                    py27_0  
pycrypto                  2.6.1                    py27_0  
python                    2.7.10                        2  
pyyaml                    3.11                     py27_1  
readline                  6.2                           2  
requests                  2.8.1                    py27_0  
sqlite                    3.8.4.1                       1  
tk                        8.5.18                        0  
yaml                      0.1.6                         0  
zlib                      1.2.8                         0
```

Environments
-------------
The "root" environment (in our case, in /var/tmp/miniconda) can be updated with new software:

```
$ conda install numpy
Package plan for installation in environment /var/tmp/miniconda:

The following packages will be downloaded:

    package                    |            build
    ---------------------------|-----------------
    libgfortran-1.0            |                0         170 KB
    openblas-0.2.14            |                3         3.5 MB
    numpy-1.10.1               |           py27_0         5.9 MB
    setuptools-18.4            |           py27_0         342 KB
    wheel-0.26.0               |           py27_1          76 KB
    conda-3.18.5               |           py27_0         176 KB
    pip-7.1.2                  |           py27_0         1.4 MB
    ------------------------------------------------------------
                                           Total:        11.5 MB

The following NEW packages will be INSTALLED:

    libgfortran: 1.0-0        
    numpy:       1.10.1-py27_0
    openblas:    0.2.14-3     
    pip:         7.1.2-py27_0 
    setuptools:  18.4-py27_0  
    wheel:       0.26.0-py27_1

The following packages will be UPDATED:

    conda:       3.18.3-py27_0 --> 3.18.5-py27_0

```

Alternatively we can create a completely clean "virtual environment", whilst the names aren't important, let's name it "py3k":

```
$ conda create -n py3k python=3

Package plan for installation in environment /var/tmp/miniconda/envs/py3k:

The following packages will be downloaded:

    package                    |            build
    ---------------------------|-----------------
    xz-5.0.5                   |                0         504 KB
    python-3.5.0               |                1        16.6 MB
    setuptools-18.4            |           py35_0         345 KB
    wheel-0.26.0               |           py35_1          77 KB
    pip-7.1.2                  |           py35_0         1.4 MB
    ------------------------------------------------------------
                                           Total:        19.0 MB

The following NEW packages will be INSTALLED:

    openssl:    1.0.2d-0     
    pip:        7.1.2-py35_0 
    python:     3.5.0-1      
    readline:   6.2-2        
    setuptools: 18.4-py35_0  
    sqlite:     3.8.4.1-1    
    tk:         8.5.18-0     
    wheel:      0.26.0-py35_1
    xz:         5.0.5-0      
    zlib:       1.2.8-0
...
#
# To activate this environment, use:
# $ source activate py3k
#
# To deactivate this environment, use:
# $ source deactivate
#
```

We can call this python directly (with ``/var/tmp/miniconda/envs/py3k/bin/python``) or get conda to put the "py3k" environment on our PATH:

```
$ source activate py3k
$ python --version
Python 3.5.0
```

Channels
========
By default, conda looks to ``https://repo.continuum.io/pkgs/`` for its source of available distributions. This is easy to [configure](http://conda.pydata.org/docs/config.html), and if necessary can be set on a per command basis. For example, to install biggus from the scitools channel:

```
$ conda install biggus -c scitools -n py3k 
Package plan for installation in environment /var/tmp/miniconda/envs/py3k:

The following packages will be downloaded:

    package                    |            build
    ---------------------------|-----------------
    numpy-1.10.1               |           py35_0         5.8 MB
    biggus-0.11.0              |         nppy35_0          89 KB
    ------------------------------------------------------------
                                           Total:         5.9 MB

The following NEW packages will be INSTALLED:

    biggus:      0.11.0-nppy35_0
    libgfortran: 1.0-0          
    numpy:       1.10.1-py35_0  
    openblas:    0.2.14-3      
```

Notice how numpy and biggus were downloaded, but openblas and libgfortran were not. This is because those packages were already downloaded when we installed numpy into our root environment. Those distributions already downloaded are stored in the package cache (in our case /var/tmp/miniconda/pkgs).

Distributions
=============
The distributions we have already downloaded are stored in our package cache. If we take a closer look at the package cache, we will see there is more going on than just a download cache:

```
$ ls /var/tmp/miniconda/pkgs/libgfortran-1.0-0.tar.bz2
$ ls /var/tmp/miniconda/pkgs/libgfortran-1.0-0        
info  lib
$ ls -ltr /var/tmp/miniconda/pkgs/libgfortran-1.0-0/*
lib:
-rwxrwxr-x 3 pelson 619320 Aug 20 18:52 libgfortran.so.1.0.0
lrwxrwxrwx 1 pelson     20 Nov 18 09:29 libgfortran.so.1 -> libgfortran.so.1.0.0

info:
-rw-rw-r-- 1 pelson   0 Aug 20 18:52 requires
-rw-rw-r-- 1 pelson 113 Aug 20 18:52 meta
-rw-rw-r-- 1 pelson 216 Aug 20 18:52 index.json
-rw-rw-r-- 1 pelson  46 Aug 20 18:52 files
```

Notice that the distributions are coming to us as "tar.bz2" archives and in order to make use of these distributions, conda has expanded the archive in the package cache. This distribution directory is a mirror of how the package would be installed into the target "prefix" (e.g. /usr/local/ or /var/tmp/miniconda/envs/py3k), along with additional metadata for conda to understand what package being installed consists of.

The libgfortran package is relatively simple, it contains just 2 files (one of which a symlink) and has no dependencies, as we can see by inspecting the "depends" section of info/index.json ourselves:

```
$ cat libgfortran-1.0-0/info/index.json
{
  "arch": "x86_64", 
  "build": "0", 
  "build_number": 0, 
  "depends": [], 
  "license": "GPL3", 
  "name": "libgfortran", 
  "platform": "linux", 
  "subdir": "linux-64", 
  "version": "1.0"
}
```

One subtlety you may have noticed when we listed the libgfortran/lib directory was libfortran's link-count. Let's take another look:

```
$ ls -ltr /var/tmp/miniconda/pkgs/libgfortran-1.0-0/lib/libgfortran.so.1.0.0 
-rwxrwxr-x 3 pelson 619320 Aug 20 18:52 /var/tmp/miniconda/pkgs/libgfortran-1.0-0/lib/libgfortran.so.1.0.0
```

Whilst we haven't explicitly installed it, libgfortran turned up in both of our environments (the root and our py3k), and we will see that conda has been able to reuse the inode from the package cache's ".so" for the deployed environments:

```
$ ls -i /var/tmp/miniconda/pkgs/libgfortran-1.0-0/lib/libgfortran.so.1.0.0 
397362  ...
$ ls -i /var/tmp/miniconda/envs/py3k/lib/libgfortran.so.1.0.0
397362  ...
$ ls -i /var/tmp/miniconda/lib/libgfortran.so.1.0.0
397362  ...
```

For this reason, conda environments (on the same disk partition) are typically lightweight.

Relocatability
---------------
In order to deploy executables to prefixes which weren't the original compile target, conda has to understand the binary executable format and update the necessary (r)paths to allow shared object resolution. For example, a typical numpy build contains an RPATH which points to its install location:

```
$ objdump -x /usr/local/lib/python2.7/site-packages/numpy/core/multiarray.cpython-35m-x86_64-linux-gnu.so | grep RPATH 
  RPATH                /usr/local/lib
```

Of course, this just wont work if we wanted to deploy the contents of ``/usr/local/`` anywhere else. Therefore, conda provides tools to generalise this RPATH definition using the standard $ORIGIN (relative) form:

```
objdump -x /var/tmp/miniconda/pkgs/numpy-1.10.1-py35_0/lib/python3.5/site-packages/numpy/core/multiarray.cpython-35m-x86_64-linux-gnu.so | grep RPATH
  RPATH                $ORIGIN/../../../..
```

This relative RPATH means that not only can we deploy the so (along with the pre-requisite dependencies) to any prefix, but we can also use *exactly* the same file for efficiency.

Of course, not everything can be relocated nicely. Binary and text files alike regularly hard-code their install prefix into the deployed package. For example, "idle" is a Python based editor which comes as part of the standard python distribution - it is installed as a script in the "bin" directory, and its shebang points to the absolute Python path which would have come from the "configure --prefix" step when compiling Python:

```
head -n 1 /usr/local/bin/idle
#!/usr/local/bin/python2.7
```

Again, if conda were just to deploy these hard-coded prefix files naively when installing to an environment, the Python found (if found at all) will not be the python that is installed into the environment.

There is no reconciliation here, shebang does not have an equivalent ``$ORIGIN`` style relative path form, so conda is forced to define these shebangs in absolute form. In these situations there is no efficient sharing of the inode, though in most cases this isn't a big deal - it is typical for these kinds of scripts to be light-weight wrappers on other functionality (e.g. the IDLE script is ~5 lines). If we inspect the package cache for the python package, we will see that the conda metadata is sufficient to tell us that conda would do prefix replacement on some files:

```
$ cat /var/tmp/miniconda/pkgs/python-3.5.0-1/info/has_prefix | grep idle
bin/idle3.5
$ head -n 1 /var/tmp/miniconda/pkgs/python-3.5.0-1/bin/idle3.5
#!/opt/anaconda1anaconda2anaconda3/bin/python
$ head -n 1 /var/tmp/miniconda/envs/py3k/bin/idle3.5          
#!/var/tmp/miniconda/envs/py3k/bin/python3
```

Similar replacement may occur on binary files where necessary (e.g. a binary hard-codes its own path to access its non-compiled resources).

conda build
===========
Whilst it is perfectly feasible to produce a conda distribution (i.e. the .tar.bz2) by hand, ``conda build`` has been designed to make it easy to build reproducible build "recipes".

Recipes
---------
A conda recipe for a single package consists of a [``meta.yaml``](http://conda.pydata.org/docs/building/meta-yaml.html) file and a script which defines the build steps for the package. There is no requirement on the type of build process used - provided the installation can be scripted, it can be defined as a conda recipe. A typical recipe may look something like:

```
$ cat biggus/meta.yaml
package:
    name: biggus
    version: "0.12.0"

source:
    git_url: https://github.com/SciTools/biggus.git
    git_tag: v0.12.0

build:
  number: 0

requirements:
    build:
        - python
        - setuptools

    run:
        - python
        - numpy

test:
    imports:
        - biggus

about:
    home: https://pypi.python.org/pypi/Biggus
    license: LGPL
    summary: Virtual large arrays and lazy evaluation.
```

```
$ cat biggus/build.sh:
$PYTHON setup.py install
```

This recipe can be built with conda-build (once we install it with ``conda install conda-build``):

```
$ conda build ./biggus
Removing old build environment
Removing old work directory
BUILD START: biggus-0.12.0-py27_0
Fetching package metadata: ......
Solving package specifications: .............
The following NEW packages will be INSTALLED:

    openssl:    1.0.2d-0     
    pip:        7.1.2-py27_0 
    python:     2.7.10-2     
    readline:   6.2-2        
    setuptools: 18.4-py27_0  
    sqlite:     3.8.4.1-1    
    tk:         8.5.18-0     
    wheel:      0.26.0-py27_1
    zlib:       1.2.8-0      

Linking packages ...

Removing old work directory
Initialized empty Git repository in /var/tmp/miniconda/conda-bld/git_cache/__github.com_SciTools_biggus.git/
remote: Counting objects: 1611, done.
Package: biggus-0.12.0-py27_0
source tree in: /var/tmp/miniconda/conda-bld/work
+ /var/tmp/miniconda/envs/_build/bin/python setup.py install
running install
running build_py
creating build/lib/biggus
copying biggus/__init__.py -> build/lib/biggus
byte-compiling build/bdist.linux-x86_64/egg/biggus/__init__.py to __init__.pyc
Installed /var/tmp/miniconda/envs/_build/lib/python2.7/site-packages/Biggus-0.12.0-py2.7.egg
found egg dir: /var/tmp/miniconda/envs/_build/lib/python2.7/site-packages/Biggus-0.12.0-py2.7.egg
number of files: 91
Fixing permissions
Fixing permissions
BUILD END: biggus-0.12.0-py27_0
TEST START: biggus-0.12.0-py27_0
Fetching package metadata: ......
Solving package specifications: ...............
The following packages will be downloaded:

    package                    |            build
    ---------------------------|-----------------
    biggus-0.12.0              |           py27_0          84 KB

The following NEW packages will be INSTALLED:

    biggus:      0.12.0-py27_0
    libgfortran: 1.0-0        
    numpy:       1.10.1-py27_0
    openblas:    0.2.14-3     
    openssl:     1.0.2d-0     
    pip:         7.1.2-py27_0 
    python:      2.7.10-2     
    readline:    6.2-2        
    setuptools:  18.4-py27_0  
    sqlite:      3.8.4.1-1    
    tk:          8.5.18-0     
    wheel:       0.26.0-py27_1
    zlib:        1.2.8-0      

===== testing package: biggus-0.12.0-py27_0 =====
import: u'biggus'
===== biggus-0.12.0-py27_0 OK =====
TEST END: biggus-0.12.0-py27_0
```

In order to fulfil the build, conda-build has cloned the source we defined, put it into a convenient location, created a clean environment with the build-time dependencies and then executed our ``build.sh`` script. This will result in biggus being installed into the clean environment, at which point, conda inspects the new files and creates our resulting ``.tar.bz2`` distribution. In order to ensure that the distribution is as expected, conda then installs the distribution into another clean environment along with its runtime dependencies, and runs a set of tests as defined in the recipe (in our case, it was simply a test to ensure that we can import biggus).

It is worth noting that the inspection phase above includes inspection of the new files for any hard-coded install prefix definitions (both binary and text) - for this reason, it is very easy to define a simple conda recipe which produces a fully relocatable distribution.

Sources of conda recipes
-------------------------
Whilst conda.anaconda.org provides an excellent service for sharing *built* binary distributions, many institutions will want to build their own distributions. For this reason there are a number of public repositories providing conda recipes which can be inspected and used as the basis for bespoke builds.

The original repository at https://github.com/conda/conda-recipes provides a huge number of recipes, however a number of those have become stale, and the quality of the recipes is not consistent. For this reason, [conda-recipes-scitools](https://github.com/SciTools/conda-recipes-scitools) was the first repository of its kind to automate the test, build and upload of distributions from the recipes defined within its repository. With this automation in place, merging a simple PR to update a version number is all that is needed to make new builds available for users to install on Linux, OSX and Windows.