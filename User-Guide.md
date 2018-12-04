# Description
This user guide is intended to be as minimal as possible. We work on integrating more comprehensive user guide on our web page, which will also host the documented code.

# Import LumiML



In order to use `lumiml`, it needs to be in python search path. You can either change the configuration OS wide, or include it in every Python script or Jupyter notebook in which you intend to use `lumiml`.

``` python
import os
import sys
sys.path.append(os.path.abspath('path/to/lumiml/'))
```

# Generating Features Using Histogram Basis
As explained in our [paper](https://pubs.acs.org/doi/10.1021/acsphotonics.8b01047), we can use different basis expansion in order to calculate decay rate distribution. Here, we will use histogram basis as an example. To generate features using histogram basis, you should use `HistBasisFeatures` class.

```python
import numpy as np
from lumiml.base import HistBasisFeatures

# fastest decay rate
g_max = 1
# slowest decay rate
g_min = 1e-3
# resolution
omega = np.pi
# should we fit for background (with_bias=True), or the background is subtracted (with_bias=False)
# fix the smallest decay rate used with fix_low_end=True

hbf = HistBasisFeatures(g_min=g_min, g_max=g_max, omega=omega, with_bias=False, fix_low_end=True)
```

In order to generate the vector of decay rates, one needs to call the `fit()` method of `HistBasisFeatures` class. To generate the features matrix `X`, you would need the actual data. Let's __assume__ here that you __have provided__ two numpy arrays `t` and `y`, for time and the signal to be analyzed, respectively. It is important that `t.shape == y.shape`.

Then, one creates features matrix using `fit_transform()` method from `HistBasisFeatures` class:
```python
# generate the features
X = hbf.fit_transform(t[:,np.newaxis])
```
It is __essential__ to use `t[:, np.newaxis]` when using `fit_transform()` when generating features. This is needed so the numpy can properly do fast multiplications when generating the features matrix. 


# Calculating Decay Rate Distribution

In order to calculate the decay rate distribution, the appropriate estimators should be imported. As explained in the paper, we use Poisson statistics to describe time-resolved photoluminescence measurements. `lumiml` provides basic estimator `PoissonElasticNet`, which tries to minimize the Poisson negative log-likelihood with penalty terms taken into account. 

However, in order to optimize the regularization, optimal parameters `alpha` and `l1_ratio` should be found. Please note here that finding both parameters at the same time using cross-validation should be done using nested cross-validation (see explanation [here]()). Alternatively, you can keep one hold-out (validation set) and use that one to test for `l1_ratio` and use standard _k-fold cross-validation_ to find `alpha`.

Cross-validation can be used either through `scikit-learn` library or with class `PoissonElasticNetCV` in `lumiml`.


```python
from lumiml.model_selection import PoissonElasticNetCV
from lumiml.models import PoissonElasticNet

# define the estimator
# here, alpha is given as a placeholder, if you use cross-validation to find optimal alpha, it will be reset
# l1_ratio is 0.5 by default
# INFO: default algorithm is nlopt.NELDER_MEAD

penet = PoissonElasticNet(
    alpha=1e-8,
    fix_intercept=True, # do not fit for the background ==> value should be provided
    intercept_guess=0,  # value for the background counts
    max_iter=50000,     # value for the max number of iterations
    l1_ratio = 0.5      # l1_ratio
)

# Helper class for performing cross-validation
penet_cv = PoissonElasticNetCV(
    estimator=penet,                                # define the estimator --> please read the code above
    param_grid={'alpha': np.logspace(-9, -5, 31)},  # define the parameter space to optimize
    cv=3,                                           # cross-validation strategy cv=3 will do 3-fold cross-validation
    verbose=1,                                      # level of text written during computation. For max. speed, please set to 0
    n_jobs=2                                        # Multi-threading. n_jobs=2 will use two threads; n_jobs=-1 will use all resources available
)


# Now, you can fit the model

penet_cv.fit(X,y)

```


