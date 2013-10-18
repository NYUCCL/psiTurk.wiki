**psiTurk** is a primarily python-based project that can be installed on any computer which supports python.  However, currently **psiTurk** is _not_ supported on Windows (see below).  It works on most unix variants including Mac OS X, BSD, and Linux.  

When **psiTurk** is successfully installed, you will have a new command line tool available called `psiturk`.  The `psiturk` command provides a number of functions including launching the dashboard.  **psiTurk** comes with a number of dependencies on other python packages which will be automatically installed when you use the python package manager (`pip`).

<a name="reqs"/>
##  Requirements

Prior to installing **psiTurk**, your system should have the following packages installed:

1. **A python installation (<= v2.7).** We recommend the [Enthough python distribution](https://www.enthought.com/products/epd/free/) on Apple OS X.
2. **The `pip` package manager.**  See below for notes on how to install this if you don't already have it.  
3. **A command line tool.** (e.g., Terminal.app on Mac OS X)
4. **A web browser.** A WebKit compatible browser such as FireFox, Safari, or Chrome are recommended.  This is necessary to use the **psiTurk** dashboard.
5. **A C compiler.** Some of the packages that **psiTurk** depends on may require a c-compiler to install.  See the [system-specific notes](#systemnotes) for more info.


## Installation steps

To install the package there are two options currently.  First, the current stable release of **psiTurk** is hosted on the python package index [pypi](https://pypi.python.org/pypi).  As a result it can easily be installed as a standard python package using the python package manager tool `pip`.  Alternatively you can install directly from the development or master (i.e., stable) branch on [github](https://github.com/NYUCCL/psiTurk).  The following instructions describe the general process.  In addition, system specific notes are provided below.

### <a name="pypiinstall"/> Install stable version via pypi

The easiest way to install PsiTurk is via `pip`. If you don't already have `pip`, you
can install it by typing the following in a terminal:

    cd /tmp  # Just to put us in a directory that will be cleaned up periodically
    curl -O https://raw.github.com/pypa/pip/master/contrib/get-pip.py
    python get-pip.py  # If you get a permissions error, try typing sudo python get-pip.py

Once `pip` is installed, type into a terminal:

    pip install psiturk

If this doesn't work, try 

    sudo pip install psiturk

### <a name="gitinstall"/> Install directly from github

You can also install the latest version directly from github using `pip`.  To install the latest stable branch follow the instructions above to install `pip` and:

    sudo pip install git+git://github.com/NYUCCL/psiTurk.git@master

or 

    sudo pip install git+git://github.com/NYUCCL/psiTurk.git@dev

for the bleeding-edge development version.

<a name="systemnotes" />
## System-specific notes

<a name="mac"/>
###  Mac

Mac users will need to install a C compiler via XCode; to do so, install XCode from the App store. Once you have downloaded it, install the command line tools from the preferences as instructed
[here](http://stackoverflow.com/a/9353468/62179).

<a name="linux"/>
###  Linux

<a name="windows"/>
###  Windows

**psiTurk** is currently not supported on Windows.  This is due to a technical limitation in the ability to run server processes on Windows.  We currently recommend that Windows users try a cloud-based install such as [openshift](https://www.openshift.com).

<a name="cloud"/>
###  Cloud-based install 

If your local computer does not support **psiTurk** is it still possible to use the package by using a free hosting solution such as [openshift](https://www.openshift.com/).