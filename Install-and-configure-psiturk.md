To get psiTurk up and running on your local computer, you need to do two things:

1. [Install psiTurk](#install-psiturk)
2. [Configure psiTurk](#configure-psiturk)

## Install psiturk
psiTurk requires a C complier so OSX users will need to download the XCode C complier. Before installing psiTurk, install the XCode C complier via the terminal by typing the command:
```
xcode-select --install
```
If you receive the error message below, this means you already have XCode installed and can proceed to the installation options.
![](https://www.dropbox.com/s/mes8s8n0xunr0k3/Screenshot%202016-06-27%2012.48.51.png?dl=1)

There are a number of ways to install psiTurk on your local machine.  Here are the two ways I recommend for OSX:

1. [Install psiTurk into default python](#install-psiturk-into-default-python)
2. [Install psiTurk into a conda environment](#install-psiturk-into-a-conda-environment)


### Install psiTurk into default python
The simplest way to get psiTurk up and running is to just run:  
```
sudo pip install git+git://github.com/NYUCCL/psiTurk.git@master
```
See the [psiTurk documentation](http://psiturk.readthedocs.io/en/latest/install.html#installation-requirements) for updated installation instructions and troubleshooting tips.

### Install psiTurk into a conda environment
I install psiTurk on my machines in a conda environment.  These instructions assume that you use miniconda as your python distribution. Before you can follow these instructions you must install miniconda.  For instructions on how to do that, visit [guide.kathrynschuler.com/computer-setup](http://guide.kathrynschuler.com/tools/computer-setup.html#get-minconda).

 Create a new conda environment named psiturk
```
conda create --name psiturk pip
```
Enter your new conda environment
```
source activate psiturk
```
Install the latest stable version of psiturk into that environment.
```
sudo pip install git+git://github.com/NYUCCL/psiTurk.git@master
```

## Configure psiturk
