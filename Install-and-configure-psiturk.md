To get psiTurk up and running on your local computer, you need to do two things:

1. [Install psiTurk](#install-psiturk)
2. [Configure psiTurk](#configure-psiturk)

## Install psiturk
Before you can install psiTurk on OSX, you need to install a C complier.  Install the XCode C complier via the terminal by typing the command:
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
I install psiTurk on my machines into a conda environment, which is kind of like a virtual environment.  These instructions assume that you use miniconda as your python distribution. Before you can follow these instructions you must install miniconda.  For instructions on how to do that, visit [guide.kathrynschuler.com/computer-setup](http://guide.kathrynschuler.com/tools/computer-setup.html#get-minconda).

 Create a new conda environment named psiturk and give it the pip package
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
To leave the conda environment, type 
```
source deactivate
```

## Configure psiTurk

Before you can use psiTurk on your local machine, you need to provide your psiTurk installation with your security credentials for both your AWS account and your psiTurk Secure Ad Server account.  You created these accounts in the [previous step](Setup required accounts). 

To do this, open your psiTurk global configuration file by typing
```
open ~/.psiturkconfig
```
A text file will open that looks something like this:

![](https://www.dropbox.com/s/aja3a4zafgzq3wz/Screenshot%202016-06-27%2013.13.01.png?dl=1)

1. Enter your AWS access key and secret access key after the appropriate equals sign.
2. Enter your psiTurk access key and secret access key after the appropriate equals sign.
3. Save and close the file.

## Install and configure psiTurk complete!
You have completed the second step in running experiments on mechanical turk!  Go on to [Step 3: Modify the psiTurk templates](Modify the psiTurk templates) or return to the [main wiki page](Home) to continue to the next steps.