In order to run test the python program, activate the venv first. Then, goto `service/`. Now, execute your desired `__main__` using `python -m <module-path>` (e.g. When you have `__main__` set in `service/dnn/datasets/mnist.py`, you should goto `service/` and run `python -m dnn.datasets.mnist`.)

Note that all file references should be from the `service/` (no relative path).
Also you have to import any packages that are in `service/` or its sub-packages, you should use module-path from `service/` (again, no relative path).

TODOs:
 * When No File Found Exception is raised in `mnist.py`, we should get data from keras. 
 * Remove `__main__` from `mnist.py` (left it for now for testing purposes)
 * `__init__.py` file configurations
 * `setup.py` and `setup.cfg` configurations.