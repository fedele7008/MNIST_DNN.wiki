<h1 align="center">
    <a href="https://github.com/fedele7008/MNIST_DNN/wiki">
      <img src="https://github.com/fedele7008/MNIST_DNN/blob/main/doc/assets/mnist-dnn-media/MNIST_DNN_Banner.png" />
    </a>
    Distribution guide for Maintainers
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/python-v3.6+-blue?logo=PYTHON&style=flat-square" />
  <img src="https://img.shields.io/badge/License-MIT-9cf?style=flat-square" />
  <img src="https://img.shields.io/badge/Version-0.0.1-green?style=flat-square" />
  <img src="https://img.shields.io/badge/PR-welcome-orange?style=flat-square">
</p>

# PyPI and Test PyPI
`PyPI` and `Test PyPI` is a python package storage.

Whenever we use `pip install <package>`, the packages get pulled from the PyPI package pool. 

`PyPI` is where public release versions are uploaded, and `Test PyPI` is where test releases are uploaded.

If you are one of our maintainers, we highly suggest you register a `PyPI` account and a `Test PyPI` account (they are separate accounts)
* [Link to PyPI](https://pypi.org/)
* [Link to Test PyPI](https://test.pypi.org/)

Email John Yoon \<fedelejohn7008@gmail.com\> to request an invitation for our package maintenance access.
We have two packages each on `PyPI` and `Test PyPI`:
* mnist-dnn ([release](https://pypi.org/project/mnist-dnn/) | [test](https://test.pypi.org/project/mnist-dnn/))
* mnist-dnn-api ([release](https://pypi.org/project/mnist-dnn-api/) | [test](https://test.pypi.org/project/mnist-dnn-api/))

# Auto upload tool
Our project have auto distributing script tool ready for maintainers.

You can find this tool from the project root, `upload.sh`.

Before you upload anything, you must setup the upload access token from John Yoon \<fedelejohn7008@gmail.com\> (you will highly likely to receive the tokens when you request for the project invitation). 

## For MacOS users to setup
1. Open `terminal`
2. Goto project root directory, `MNIST_DNN`
3. run `source upload.sh -setup`
4. It will prompt user to enter the token for `PyPI`, paste the token in and hit enter
5. It will prompt user to enter the token for `Test PyPI`, paste the token in and hit enter

## For Windows users to setup
1. Open `git bash` as administrator
2. Goto project root directory, `MNIST_DNN`
3. run `source upload.sh -windows -setup`
4. It will prompt user to enter the token for `PyPI`, paste the token in and hit enter
5. It will prompt user to enter the token for `Test PyPI`, paste the token in and hit enter

***

Now that upload excess is granted, you can easily upload new version of package to `PyPI` or `PyPI`.

## For MacOS users to deploy new package
* Run `source upload.sh -api -test` to upload `mnnist-dnn-api` package to `Test PyPI`.
* Run `source upload.sh -api -release` to upload `mnist-dnn-api` package to `PyPI`.
* Run `source upload.sh -dnn -test` to upload `mnnist-dnn` package to `Test PyPI`.
* Run `source upload.sh -dnn -release` to upload `mnist-dnn` package to `PyPI`.

_*Once you run the commands above, script will automatically detect the current package version and prompt user to enter new package version. Please follow the instruction printed on the console.*_

> Run `source upload.sh -help` for more usages

## For Windows users to deploy new package
* Run `source upload.sh -windows -api -test` to upload `mnnist-dnn-api` package to `Test PyPI`.
* Run `source upload.sh -windows -api -release` to upload `mnist-dnn-api` package to `PyPI`.
* Run `source upload.sh -windows -dnn -test` to upload `mnnist-dnn` package to `Test PyPI`.
* Run `source upload.sh -windows -dnn -release` to upload `mnist-dnn` package to `PyPI`.

_*Once you run the commands above, script will automatically detect the current package version and prompt user to enter new package version. Please follow the instruction printed on the console.*_

> Run `source upload.sh -windows -help` for more usages
