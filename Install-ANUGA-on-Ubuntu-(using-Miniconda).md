# Introduction

This page describes how to use ``miniconda`` to install ``anuga`` on Ubuntu. It allows you to 
only install the packages that are needed (so is a bit quicker). 

We use ``python`` as our programming environment together with a number 
of standard python packages such as ``numpy, scipy, matplotlib, netcdf4, gdal``.  
But our preferred option is now Miniconda.

Python 2.7 is the version for which we are developing but we are actively moving ANUGA to Python 3.x as well as support for Python 2.x ceased on 1st January 2020 (https://www.infoq.com/news/2019/09/python-2-end-of-life-approaching)

# Miniconda

Download and run the [Miniconda](http://conda.pydata.org/miniconda.html) installer. 
Choose the 64 bit ``python 3.8`` version. 

On Ubuntu this would be a command like

        sh Miniconda3-latest-Linux-x86_64.sh

If it asks for whether you wish the installer to initialize Miniconda3 by running conda init? Say Yes


To ensure the path is set correctly, you should run the ``activate`` script. It lives in the ``miniconda3/bin`` directory. The ``miniconda3`` directory should be located in your home directory. 

You will have to run the ``activate`` script every time you open up a terminal to run ``anuga``. I suggest adding the command ``source ~/miniconda3/bin/activate`` to your ``.bashrc`` file. 

## ANUGA python package dependencies


Assuming ``conda`` is now installed and activated, we can create a separate environment for ``anuga`` with the required packages, via the ``conda create`` command. 

Now install all the packages via

        conda create -n anuga27 -c conda-forge python=2.7 git pip nose numpy scipy netcdf4 matplotlib gdal dill cython future openmp mpi4py

and 

        conda create -n anuga38 -c conda-forge python=3.8.2 git pip nose numpy scipy netcdf4 matplotlib gdal dill cython future openmp mpi4py gitpython


and then activate this new environment

        conda activate anuga27

or 

        conda activate anuga38 
        

## Clone ANUGA via git

Our preferred method of installing ``anuga`` and updating is to 
use ``git`` (Though you can use subverson or download a zipped file). 

To obtain the anuga repo from  github use ``git clone`` i.e.

        git clone https://github.com/GeoscienceAustralia/anuga_core.git

## Install the c compilers

You need to compile the c extensions in ANUGA. In Ubuntu you would install compiler as follows

        sudo apt install gcc g++

## Install ANUGA

You should now have an anuga_core directory.

Now go to the directory anuga_core and build and install anuga.
From the terminal, change to the ``anuga_core`` directory and run

       python setup.py install


Hopefully no errors.


# Run Unit tests


From the anuga_core directory run the unit tests via

       python runtests.py

And also run the validation tests
       python run_validations.py

# Conclusion

Hopefully all the unit tests pass. As this is bleeding edge 
there are sometimes a small number of failures as this is a 
work in progress. Have a look at the examples in the directory 
``anuga_core/examples`` and ``anuga_core/doc`` to see how to use anuga.

## Updating

From time to time you should update your version of anuga. 

Fire up a command line and run ``source ~/miniconda2/bin/activate``, 
change into the ``anuga_core`` directory and run

	git pull


Then  re-install the latest version of the code and check the unit tests via::
       
       python setup.py install
       python runtests.py
       python run_validations.py

## Installing as a developer

The setup procedure is slightly different if you are actively developing the source code. To setup the command is

       python setup.py develop

and set the path to your working directory (e.g. in your .bashrc) 
       PYTHONPATH = "Your installation directory"/anuga_core

If you are concerned with cross version development, it can be handy to run the tests as follows

       conda activate anuga38; python setup.py develop; python runtests.py; conda deactivate
       conda activate anuga27; python setup.py develop; python runtests.py; conda deactivate 

