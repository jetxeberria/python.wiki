**Index**:
* [Python](https://github.com/jetxeberria/python/wiki#python)
  * [Usage](https://github.com/jetxeberria/python/wiki#usage)
    * [Import](https://github.com/jetxeberria/python/wiki#import)
  * [Libraries](https://github.com/jetxeberria/python/wiki#libraries)
    * [SciPy](https://github.com/jetxeberria/python/wiki#scipy-web)
      * [SciPy Libary](https://github.com/jetxeberria/python/wiki#scipy-library-api-reference)
      * [Matplotlib](https://github.com/jetxeberria/python/wiki#matplotlib-api-reference)
      * [Numpy](https://github.com/jetxeberria/python/wiki#numpy-api-reference)
    * [Skimage](https://github.com/jetxeberria/python/wiki#skimage-api-reference)
  * [Utilities](https://github.com/jetxeberria/python/wiki#utilities)
    * [Use of Jupyter](https://github.com/jetxeberria/python/wiki#use-of-jupyter)
  * [Modules](https://github.com/jetxeberria/python/wiki#modules)
    * [Find modules in disk](https://github.com/jetxeberria/python/wiki#find-module-in-disk)
      * [Non built-in modules](https://github.com/jetxeberria/python/wiki#non-built-in-modules)
      * [Built-in modules](https://github.com/jetxeberria/python/wiki#built-in-modules)
    * [Environment](https://github.com/jetxeberria/python/wiki#environment)
  * [Tutorials](https://github.com/jetxeberria/python/wiki#tutorials)

____

Welcome to the python wiki!

# Python

## Usage

### Import

Import built-in libraries:
```python
import matplotlib
```
Import module from a built-in library and assign it a global name:
```python
from matplotlib import pyplot as plt
```
For multiple modules
```python
from matplotlib import pyplot as plt, colors as clr, dates
```
In general, it is recommended to import functions from submodule namespaces.
```python
# first form
from scipy import stats
stats.lomax(...)

# second form
from scipy.stats import distributions
distributions.lomax(...)
```
Second form is preferred.

## Libraries

### SciPy. [Web](https://www.scipy.org/)
SciPy is a Python-based ecosystem of open-source software for mathematics, science, and engineering,. In particular, these are some of the core packages:

| Name | Description |
| ---------- | ----------------- |
| SciPy library | Fundamental library for scientific computing |
| Matplotlib | Comprehensive 2D Plotting |
| NumPy | Base N-dimensional array package |
| IPython | Enhanced Interactive Console | 
| Simpy | Symbolic mathematics |
| Pandas | Data structures & analysis |

#### SciPy Library. [API Reference](https://docs.scipy.org/doc/scipy/reference/)
SciPy imports all the functions from the NumPy namespace, and in addition provides subpackages: More fully-featured versions of the linear algebra modules, as well as many other numerical algorithms.


#### Matplotlib. [API Reference](https://matplotlib.org/api/index.html)
- [Pyplot examples](https://matplotlib.org/examples/pylab_examples/subplots_demo.html)
- Pyplot, start suggested configuration
```python
from matplotlib import pyplot as plt
plt.rcParams["image.interpolation"] = "none"
plt.rcParams["image.cmap"] = "gray"
```

- Pyplot, quit axis from a image:
```python
from matplotlib import pyplot as plt
plt.axis('off')
```

- Pyplot, plot 4 graphs in a figure

```python
from matplotlib import pyplot as plt
import numpy as np

linear_seq = np.linspace(0, 1, 2500).reshape((50,50))
fig, axes = plt.subplots(2,2, figsize=(20,20))
ax0 = axes[0, 0]
ax1 = axes[0, 1]
ax2 = axes[1, 0]
ax3 = axes[1, 1]

ax0.imshow(linear_seq, cmap='gray')
ax0.set_title('cmap = gray')
ax1.imshow(linear_seq, cmap='cool')
ax1.set_title('cmap = cool')
ax2.imshow(linear_seq, cmap='pink')
ax2.set_title('cmap = pink')
ax3.imshow(linear_seq, cmap='Greens')
ax3.set_title('cmap = Greens')

plt.show()
```

#### Numpy. [API Reference](https://docs.scipy.org/doc/numpy-1.13.0/reference/index.html)
Easy treatment of arrays
- To create arrays
```python
import numpy as np
my_array = np.array([[False, True],[True, False]], dtype=bool)
```

- To show full arrays
```python
import numpy as np
np.set_printoptions(threshold=numpy.nan)
```

- **numpy.unique**: To count the number of elements of each value in an array
```python
import numpy as np
my_array = np.array([[1, 2, 4, 5, 6],[3, 5, 3, 2, 7],[1, 4, 6, 2, 9]])
unique, counts = np.unique(my_array, return_counts=True)
print "unique: ", unique
print "counts: ", counts
```
```python
Output:
> unique:  [1 2 3 4 5 6 7 9]
> counts:  [2 3 2 2 2 2 1 1]
```
Note: The **numpy.unique** command only works for regular ndarrays
- Manage lists as arrays and transpose it to a better view (from the previous example).
```python
print np.asarray((unique, counts)).T
```
```python
Output:
> [[1 2]
> [2 3]
> [3 2]
> [4 2]
> [5 2]
> [6 2]
> [7 1]
> [9 1]]
```
- **numpy.nonzero**: To get index of nonzero elements. Combined with boolean operations can be used for easy access of desired pixels.
```python
from matplotlib import pyplot as plt
import numpy as np

linear_seq = np.linspace(0, 1, 2500).reshape((50,50))
initial_seq = np.nonzero(linear_seq < 0.5)
print "initial sequence indexes: ", initial_seq
```
```python
Output:
initial sequence indexes: (array([ 0,  0,  0, ..., 24, 24, 24]), array([ 0,  1,  2, ..., 47, 48, 49]))
```
Now it can be easy to suppress that section of the sequence
```

fig, (ax0, ax1) = plt.subplots(1,2)
ax0.imshow(linear_seq)
ax0.set_title("linear sequence")
modified_seq = linear_seq
modified_seq[initial_seq]=0
ax1.imshow(modified_seq)
ax1.set_title("init seq removed")
```
* Save a image to a file
```python
plt.savefig("/path/to/file")
```
![Generated image](https://github.com/jetxeberria/python/blob/master/image.jpg)



### Skimage. [API Reference](http://scikit-image.org/docs/dev/api/api.html)
Provides a bunch of tools to manipulate pictures


## Utilities

### Use of Jupyter
* Used to create notebooks that mix code and text in an interactive mode, based on Ipython.
To execute it, go to the directory where the notebooks (.ipynb) are stored and type:
```
jupyter notebook
```

Automatically there is gonna be opened a web page with the contents of that directory and the notebooks there present will become interactive notebook.

* Functions help: Place the cursor in a function and press "**Shift + Tab**"
  * 1 press - Inline explanation
  * 2 press - Inline extended explanation
  * 4 press - In document full explanation

## Modules
### Find module in disk
#### Non-built-in modules: 
```python
import module
import inspect
inspect.getfile(module)
```
Usually it is in: "/usr/local/lib/python2.7/dist-packages/module/\_\_init\_\_.pyc"

#### Built-in modules:
```python
import datetime
import inspect
inspect.getfile(datetime)
```
```python
Output:
> TypeError: <module 'datetime' (built-in)> is a built-in module
```
* If it has not been installed Python from source then it is not possible to locate built-in functions as they are already compiled from some .c files. The full source can be checked at Mercurial > cpython:
[Mercurial > cpython](https://hg.python.org/cpython/file/2.7/Modules)

### Environment
* *sys.path* is a variable of module *sys* that contains the list of directories which will be searched for modules at runtime
```python
import sys
sys.path
```

* Execute it from linux terminal without joining the interactive python by typing:
```
python -c 'import sys; print "\n".join(sys.path)'
```
* Check which modules are built in by typing in Python or Ipython:
```python
import sys
sys.builtin_module_names
```

## Tutorials

* SciPy
Inspect of skimage module: [skimage-tutorials](https://github.com/scikit-image/skimage-tutorials)  
[Youtube SciPy 2015](https://www.youtube.com/watch?v=olb7R1cuzyU&t=103s)

