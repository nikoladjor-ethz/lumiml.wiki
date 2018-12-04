# Installing dependencies

## Python environment
The easiest way to work with `lumiml` is to create a new python environment. In case that you have `conda` on your computer you can do this with a simple command:

``` shell
conda create --name myenv python=3.6
```
For more information on Python environments using `conda`, please refer to `conda`'s [documentation](https://conda.io/docs/user-guide/tasks/manage-environments.html).

## Dependencies
Apart from `nlopt`, all other packages can be installed with `pip`. Activate your newly created environment and use the following:
``` shell
conda activate myenv
pip install numpy, scipy, scikit-learn, dill
```
This will generate installation of some other packages needed to run those four above.

## NLOPT
Installation of `nlopt` will depend on your operating system. For instructions regarding installation and usage of `nlopt`, please refer to the `nlopt`'s [documentation](https://nlopt.readthedocs.io/en/latest/).
