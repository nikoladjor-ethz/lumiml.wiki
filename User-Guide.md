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


