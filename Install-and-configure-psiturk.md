To get psiturk up and running on your local computer, you need to do two things:

1. [Install psiturk](#install-psiturk)
2. [Configure psiturk](#configure-psiturk)

## Install psiturk

These instructions assume that you use miniconda as your python distribution. Before you can follow these instructions you must install miniconda.  For instructions on how to do that, visit [guide.kathrynschuler.com/computer-setup](http://guide.kathrynschuler.com/tools/computer-setup.html#get-minconda).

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
