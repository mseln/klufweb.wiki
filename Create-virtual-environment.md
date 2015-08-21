To be able to run this site you will need the right python libraries installed, the easiest way to do so is to use a virtual environment.

**NOTE:** It is not possible to reallocate the virtual environment after you have initialized it. So make sure to install it somewhere you don't need to move it. I have mine installed in `~/.venvs`. I use the dot before so I don't need to see my virtual environments folder in my home folder. To install it there simply `mv` to `~/.venvs`.

Setup virtual environment:
_Special solution for Ubuntu 14.04, because pip for virtual environment is broken in 14.04._
http://askubuntu.com/questions/488529/pyvenv-3-4-error-returned-non-zero-exit-status-1

    pyvenv-3.4 --without-pip klufvenv
    source ./klufvenv/bin/activate
    wget https://pypi.python.org/packages/source/s/setuptools/setuptools-3.4.4.tar.gz
    tar -vzxf setuptools-3.4.4.tar.gz
    cd setuptools-3.4.4
    python setup.py install
    cd ..
    wget https://pypi.python.org/packages/source/p/pip/pip-1.5.6.tar.gz
    tar -vzxf pip-1.5.6.tar.gz
    cd pip-1.5.6
    python setup.py install
    cd ..
    deactivate

Activate environment

    source ./klufvenv/bin/activate

Install Django

    pip install django

Install psycopg2

    pip install psycopg2

Install BeutifulSoup4

    pip install beautifulsoup4

Install CKEditor

    pip install django-ckeditor-updated

Install pillow

    pip install pillow