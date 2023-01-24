<h1 align="center">
    <a href="https://github.com/fedele7008/MNIST_DNN/wiki">
      <img src="https://github.com/fedele7008/MNIST_DNN/blob/main/doc/assets/mnist-dnn-media/MNIST_DNN_Banner.png" />
    </a>
    Project Structure
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/python-v3.6+-blue?logo=PYTHON&style=flat-square" />
  <img src="https://img.shields.io/badge/License-MIT-9cf?style=flat-square" />
  <img src="https://img.shields.io/badge/Version-0.0.1-green?style=flat-square" />
  <img src="https://img.shields.io/badge/PR-welcome-orange?style=flat-square">
</p>

MNIST DNN stands for "MNIST Dataset Deep Neural Network" project, and our slogan is "Deep Neural Network from Scratch".

In this project, we have 3 core components: 
* MNIST_DNN
* MNIST_DNN_API
* Web-Application.

### MNIST_DNN
MNIST_DNN is a python package that is uploaded to [PyPI](https://pypi.org/project/mnist-dnn/) for pip installation. This package provides API to create and configure our own neural network model specialized for MNIST dataset. Most importantly as our slogan says, we will not use any deep learning libraries like TensorFlow or Keras. 

For our uploads, public release will be uploaded to [PyPI](https://pypi.org/) for public use; however during the developing phase, we will first upload our test versions to [Test PyPI](https://test.pypi.org/).

### MNIST_DNN_API
MNIST_DNN_API is a python package that also is uploaded to [PyPI](https://pypi.org/project/mnist-dnn-api/) for pip installation. This package's primary role is to run API server using REST API style. This package will use [Flask](https://flask.palletsprojects.com/en/2.2.x/) library to host the server on python backend and it will return trained DNN model data when user provides initial DNN model configuration. 

This package will be dependent to MNIST_DNN public release version (not the test release). And as how we work on MNIST_DNN, test release will be uploaded to [Test PyPI](https://test.pypi.org/) before the public release to [PyPI](https://pypi.org/).

### Web Application
Web-Application is user interactive web client that access to running API server(MNIST_DNN_API server). 

## Project Structure
```
MNIST_DNN/ (Project root)
├── application/                             
|   └── app.py                                   Runnable MNIST DNN API Server application
├── client/
|   └── index.html                               [Web-Application] User interactive web client
├── dev/                                         Local virtual environments for development
├── doc/                                         Assets required for README.md folders
├── packages/                                    Python packages
|   ├── api/ (Package root)                      [MNIST_DNN_API] Package root directory
|   |   ├── src/                                 [MNIST_DNN_API] Package source codes
|   |   |   └── mnist_dnn_api/                   
|   |   ├── tests/                               [MNIST_DNN_API] Unit tests
|   |   ├── LICENSE                              [MNIST_DNN_API] Package specific license: MIT
|   |   ├── MANIFEST.in                          [MNIST_DNN_API] Non-python package includes
|   |   ├── README.md                            [MNIST_DNN_API] Package specific README.md
|   |   ├── pyproject.toml                       [MNIST_DNN_API] Build dependencies
|   |   ├── requirements.txt                     [MNIST_DNN_API] Package dependencies
|   |   ├── setup.cfg                            [MNIST_DNN_API] Static package configurations
|   |   └── setup.py                             [MNIST_DNN_API] Dynamic package configurations
|   └── dnn/ (Package root)                      [MNIST_DNN] Package root directory
|       ├── src/                                 [MNIST_DNN] Package source codes
|       |   └── mnist_dnn/
|       ├── tests/                               [MNIST_DNN] Unit tests
|       ├── LICENSE                              [MNIST_DNN] Package specific license: MIT
|       ├── MANIFEST.in                          [MNIST_DNN] Non-python package includes
|       ├── README.md                            [MNIST_DNN] Package specific README.md
|       ├── pyproject.toml                       [MNIST_DNN] Build dependencies
|       ├── requirements.txt                     [MNIST_DNN] Package dependencies
|       ├── setup.cfg                            [MNIST_DNN] Static package configurations
|       └── setup.py                             [MNIST_DNN] Dynamic package configurations
├── .gitattributes                               GitHub attribute to load Large File Storage (LFS)
├── .gitignore                                   Git ignore files
├── LICENSE                                      Project license: MIT
├── README.md                                    Project README.md
├── env_setup.sh                                 Initial setup script for developers
└── upload.sh                                    Auto distribution script for maintainers
``` 
> **`dev/` folder is listed in `.gitignore` by default. This is local developing environments folder, NEVER push `dev/` to git repository.**

> We can learn more about how python packages are structured in [How to set up python packages](https://github.com/fedele7008/MNIST_DNN/wiki/How-to-set-up-Python-Packages).

## Developing phase
We will first complete MNIST_DNN package since MNIST_DNN_API is dependent on it. Then we will implement MNIST_DNN_API for opening API server. Then finally, we can create front-end Web-Application for users.

`MNIST_DNN > MNIST_DNN_API > Web-Application` 