## pip upgrade
```shell
(PY3_VENV) root@r2d2:/home/tao# pip install --upgrade pipRequirement already up-to-date: pip in /home/aardvark/tools/VENV/PY3_VENV/lib/python3.6/site-packages (19.0.3)
No metadata found in /home/aardvark/tools/VENV/PY3_VENV/lib/python3.6/site-packages
Could not install packages due to an EnvironmentError: [Errno 2] No such file or directory: '/home/aardvark/tools/VENV/PY3_VENV/lib/python3.6/site-packages/pip-19.0.3.dist-info/METADATA'
```
Possibly because I used normal user `tao` to upgrade this pip in the virtual environment, and stopped with an `permission denied` error. But this operation create a file in 
```
(PY3_VENV) root@r2d2:/home/tao# ls /home/aardvark/tools/VENV/PY3_VENV/lib/python3.6/site-packages/pip-19.0.3.dist-info
entry_points.txt
```
Removing this file and re-upgrade again. It works!

## NumPy import error
```shell
(PY3_VENV) root@r2d2:/home/tao# python
Python 3.6.4 (default, Mar  6 2018, 11:51:57) 
[GCC 4.6.3] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import numpy
Traceback (most recent call last):
  File "/home/aardvark/tools/VENV/PY3_VENV/lib/python3.6/site-packages/numpy/core/__init__.py", line 40, in <module>
    from . import multiarray
ImportError: libopenblasp-r0-39a31c03.2.18.so: cannot open shared object file: No such file or directory

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/home/aardvark/tools/VENV/PY3_VENV/lib/python3.6/site-packages/numpy/__init__.py", line 142, in <module>
    from . import core
  File "/home/aardvark/tools/VENV/PY3_VENV/lib/python3.6/site-packages/numpy/core/__init__.py", line 71, in <module>
    raise ImportError(msg)
ImportError: 

IMPORTANT: PLEASE READ THIS FOR ADVICE ON HOW TO SOLVE THIS ISSUE!

Importing the multiarray numpy extension module failed.  Most
likely you are trying to import a failed build of numpy.
Here is how to proceed:
- If you're working with a numpy git repository, try `git clean -xdf`
  (removes all files not under version control) and rebuild numpy.
- If you are simply trying to use the numpy version that you have installed:
  your installation is broken - please reinstall numpy.
- If you have already reinstalled and that did not fix the problem, then:
  1. Check that you are using the Python you expect (you're using /home/aardvark/tools/VENV/PY3_VENV/bin/python),
     and that you have no directories in your PATH or PYTHONPATH that can
     interfere with the Python and numpy versions you're trying to use.
  2. If (1) looks fine, you can open a new issue at
     https://github.com/numpy/numpy/issues.  Please include details on:
     - how you installed Python
     - how you installed numpy
     - your operating system
     - whether or not you have multiple versions of Python installed
     - if you built from source, your compiler versions and ideally a build log

     Note: this error has many possible causes, so please don't comment on
     an existing issue about this - open a new one instead.

Original error was: libopenblasp-r0-39a31c03.2.18.so: cannot open shared object file: No such file or directory
```

