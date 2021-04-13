# Installing EXSCLAIM
There are multiple ways to use EXSCLAIM. If you wish to develop or modify the source code, see [Git Clone](#git-clone) installation instructions. If you simply wish to utilize the package, see the [Pip](#pip) installation instructions. For utilizing EXSCLAIM's User Interface (which is useful if you want to avoid writing any code or want an easy to way to view results), see [[UI|User Interface]] instructions. 
If you run into errors, please check [[Troubleshooting|Troubleshooting]]

## Requirements
You need a working python 3.6+ installation to be able to use EXSCLAIM! We recommend using a conda or virtualenv environment to install dependencies. 

## Methods

### Pip
To install the latest stable release:
```
pip install --extra-index-url https://test.pypi.org/simple/ exsclaim-materialeyes
python -m spacy download en_core_web_sm
```

### Git Clone
To install for development, run the following commands (it is recommended to run in a conda or python virtual environment):
```
git clone https://github.com/MaterialEyes/exsclaim.git
cd exsclaim
python setup.py install
python -m spacy download en_core_web_sm
```

## Testing the installation

To test the installation was successful, run the following command:
```
$ exsclaim test
```
You should see something like this, and then results in the extracted/nature-test/ directory
```
Running Journal Scraper
GET request: https://www.nature.com/.....
>>>> (1 of 2) ....
```
The first time you run the pipeline may take a long time, as you must download model checkpoints.