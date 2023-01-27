<h1 align="center">
    <a href="https://github.com/fedele7008/MNIST_DNN/wiki">
      <img src="https://github.com/fedele7008/MNIST_DNN/blob/main/doc/assets/mnist-dnn-media/MNIST_DNN_Banner.png" />
    </a>
    Project Initial Setup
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

**First, clone the project in your local directory**

1. Open the `terminal`
2. Use `cd <path>` to go to the desired directory where you will going to download the project repository
3. Run `git clone https://github.com/fedele7008/MNIST_DNN.git` to download

**Then, finish the initial setup for the project**
1. in the `terminal`, go into the project directory `MNIST_DNN`
2. run `source env_setup.sh`

> After running `source env_setup.sh`, it would automatically install a virtual environment for our project development.

**When you finish the setup, go to [here](#more).**

<h1 id="windows">Windows</h1>

**If you are running the project in windows, please follow the steps carefully**

1. Run `git bash` as administrator (you must run this as administrator)
2. Use `cd <path>` to go to the desired directory where you will going to download the project repository
3. Run `git clone https://github.com/fedele7008/MNIST_DNN.git` to download the repository
4. Run `cd MNIST_DNN` to get into the project root directory
5. Run `source env_setup.sh -windows`

> After running `source env_setup.sh -windows`, it would automatically install a virtual environment for our project development.

**When you finish the setup, go to [here](#more).**

<h1 id="more">After the Initial Setup</h1>

After you finish the initial setup guide above, the `env_setup.sh` script should have successfully created virtual environments for our project.

These environments are located within the folder named `dev/`, and each environment has python libraries installed for our projects. (this `dev/` should not be uploaded to the git)

There are three virtual environments in `dev/`:
1. publish-venv
2. mnist-dnn-venv
3. mnist-dnn-api-venv

> you would probably never use `publish-venv` manually, and it contains required python libraries for package deployment to PyPI.

When you are working on `package/dnn`, you should activate `mnist-dnn-venv`:
* **If you are using MacOS:** run `source dev/mnist-dnn-venv/bin/activate` from project root (terminal)
* **If you are using Windows:** run `source dev/mnist-dnn-venv/Scripts/activate` from the project root (git bash)

When you are working on `package/api`, you should activate `mnist-dnn-api-venv`:
* **If you are using MacOS:** run `source dev/mnist-dnn-api-venv/bin/activate` from project root (terminal)
* **If you are using Windows:** run `source dev/mnist-dnn-api-venv/Scripts/activate` from the project root (git bash)

While these virtual environments are activated, we can import our packages in python script.

**To deactivate the virtual environment, run `deactivate`.**

_Note that our `mnist_dnn` package is an executable module. While `mnist-dnn-venv` is activated, run `python -m mnist_dnn` to run the python script in `packages/dnn/src/mnist_dnn/__main__.py`._