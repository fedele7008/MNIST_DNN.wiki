<h1 align="center">
    <a href="https://github.com/fedele7008/MNIST_DNN/wiki">
      <img src="https://github.com/fedele7008/MNIST_DNN/blob/main/doc/assets/mnist-dnn-media/MNIST_DNN_Banner.png" />
    </a>
    Prerequisite Installations
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/python-v3.6+-blue?logo=PYTHON&style=flat-square" />
  <img src="https://img.shields.io/badge/License-MIT-9cf?style=flat-square" />
  <img src="https://img.shields.io/badge/Version-0.0.1-green?style=flat-square" />
  <img src="https://img.shields.io/badge/PR-welcome-orange?style=flat-square">
</p>

<p align="center">
  <a href="#macos">MacOS</a> •
  <a href="#windows">Windows</a>
</p>

<h1 id="macos">MacOS</h1>

**if you are using MacOS, first install [HomeBrew](https://brew.sh/) if you have not installed it yet.**

1. Turn on the `terminal`
2. run `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` on the terminal
3. run `echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/«user-id»/.zprofile` (replace `«user-id»` by your user ID, you can check your user ID if you run `whoami` on the terminal)
4. run `eval "$(/opt/homebrew/bin/brew shellenv)"`

You can check HomeBrew is successfully installed by running `homebrew --version`.

**Then install the [git](https://git-scm.com/download/mac) using homebrew.**
1. Turn on the `terminal`
2. run `brew install git`

You can check git is successfully installed by running `git --version`.\
You may have to setup your git profile after installation, if you haven't configured your git account already run:\
`git config --global user.name «GitHub-username»` (replace `«GitHub-username»` with your GitHub username)\
`git config --global user.email «GitHub-email»` (replace `«GitHub-email»` with your GitHub email)

**Now install the [git-lfs](https://docs.github.com/en/repositories/working-with-files/managing-large-files/installing-git-large-file-storage) using homebrew.**
1. Turn on the `terminal`
2. run `brew install git-lfs`
3. run `git lfs install`

Git-LFS is for "Large File Storage", this is where git store large files (we have our MNIST Dataset stored here)

**Finally, install the proper [python](https://www.python.org/) (python version should be at least 3.6 or higher, and preferably 3.10 is recommended)**
* If you download from the website, it is non-homebrew version python. Homebrew installed version and non-homebrew version are essentially the same, but the only difference between them is the installed location. We will not handle python install guide using homebrew here. (just choose the sufficient version from the python official website and install it). 
* pip3 would be automatically installed along with python3. check if python3 and pip3 is working correctly by running `python3 --version` and `pip3 --version` on the terminal. 

<h1 id="windows">Windows</h1>

**If you are using Windows, first install the [git](https://gitforwindows.org/) if you haven't already.**
* During the installation, when the installer asks you to "select components", enable the checks on `Windows Explorer integration > Git Bash Here` and `Git LFS (Large File Support)`. Any other options are optional to your favor. 

**Once Git and Git Bash is successfully installed, open "Git Bash" as administrator.**

**Try run `python3`**
* If this opens you a Microsoft Store link to python, install what's one the screen. (with python version at least 3.6 and preferably 3.10).
* If this opens python interpreter, you are all good (just check if the python version is valid).
    * You can close the python interpreter by typing `exit()`

**Now, try run `pip3 --version`**
* If this shows up correct version of python, we are good to go.
* If this shows up different version of python than we installed above, it's possibly because some old environment path remaining from old python interpreter is remaining. 