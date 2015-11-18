A quick outline of conda
-------------------------

Concepts
========

 * Miniconda
 * Environment
 * Channel
 * Distribution
   * Relocatability
 * Package
 * Package cache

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
===========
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

