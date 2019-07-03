# Introduction

``anuga`` is developed on Linux (Ubuntu) and hence the installation on Linux (Ubuntu) 
is more streamlined. But it is possible to install on windows. 
First you need to install the required ``python`` environment, 
then download the ``anuga`` source and then compile and test. 
The most time consuming part of the process is getting the ``python`` environment setup. 

This page describes how to use ``miniconda`` as it allows you to 
only install the packages that are needed (so is a bit quicker). 

We use ``python`` as our programming environment together with a number 
of standard python packages such as ``numpy, scipy, matplotlib, netcdf4, gdal``.  
One way to install all the required packages is to use a distribution 
like ``python_xy``, ``Anaconda`` and the related ``miniconda`` 
environments. Also it is possible to download the appropriate 
pre-compiled packages using the
[[Gohlke Binaries|Install-ANUGA-on-Windows-using-Gohlke-Binaries]].

But our preferred option is now Miniconda.

# Miniconda


Download and run the [Miniconda](http://conda.pydata.org/miniconda.html) installer.

Choose either the win64 or the win32 ``python 2.7`` version. 
Python 2.7 is the version for which we are developing.

The ``miniconda`` installation should create a shortcut which will provide a command window with ``conda`` activated.

Alternatively you will need to fire up your own command window and run the  ``activate.bat`` script. The script lives in the ``miniconda\scripts`` directory. The ``miniconda`` directory should be located in your home directory. 
You will have to run the ``activate.bat`` script every time you open up the command line to run ``anuga``. 

## Anuga python package dependencies


Assuming ``conda`` is now installed,  we need to install 
a number of other packages, via the ``conda install`` command. 

Fire up the ``miniconda`` command window and install all the packages via

	conda install -c conda-forge python=2.7 git pip nose numpy scipy netcdf4 matplotlib gdal dill m2w64-toolchain libpython

## Clone anuga via git

Our preferred method of installing ``anuga`` and updating is to 
use ``git`` (Though you can download a zipped file from the ``github`` site). 

To obtain the anuga repo from  github use ``git clone`` i.e.

        git clone https://github.com/GeoscienceAustralia/anuga_core.git

## Install ANUGA

You should now have an anuga_core directory.

Now go to the directory anuga_core and build and install anuga.
From the ``miniconda`` command window, change to the ``anuga_core`` directory and run
    
       cd anuga_core
       python setup.py install 

Hopefully no errors.


# Run Unit tests


From the ``anuga_core`` directory run the unit tests via

       python runtests.py

Hopefully all the unit tests pass. As this is bleeding edge 
there are sometimes a small number of failures as this is a 
work in progress. 

(At the moment (03/07/2019) there is a problem with the 64 bit installation. The ``conda`` package ``gdal`` has problems which leads to 13 errors associated with ``plot_utils`` functions. All other functions are working.) 

## Where to Now

Have a look at the examples in the directory 
``anuga_core/examples`` and ``anuga_core/doc`` to see how to use anuga.

Also check out our [online notebooks.](https://github.com/stoiver/anuga-clinic-2018)


## Updating

From time to time you should update your version of anuga. 

Fire up the ``miniconda`` command window, 
change into the ``anuga_core`` directory and run

	git pull

Then  re-install the latest version of the code and check the unit tests via::
       
       python setup.py clean
       python setup.py install 
       python runtests.py

