**Index**:
* [Python](https://github.com/jetxeberria/python/wiki#python)
  * [Usage](https://github.com/jetxeberria/python/wiki#usage)
    * [Import](https://github.com/jetxeberria/python/wiki#import)
    * [Docstrings](https://github.com/jetxeberria/python/wiki#docstrings)
    * [Help](https://github.com/jetxeberria/python/wiki#help)
    * [IPython](https://github.com/jetxeberria/python/wiki#ipython)
    * [System Interaction](https://github.com/jetxeberria/python/wiki#system-interaction)
    * [Printing Hacks](https://github.com/jetxeberria/python/wiki#printing-hacks)
  * [Libraries](https://github.com/jetxeberria/python/wiki#libraries)
    * [SciPy](https://github.com/jetxeberria/python/wiki#scipy-web)
      * [SciPy Libary](https://github.com/jetxeberria/python/wiki#scipy-library-api-reference)
      * [Matplotlib](https://github.com/jetxeberria/python/wiki#matplotlib-api-reference)
      * [Numpy](https://github.com/jetxeberria/python/wiki#numpy-api-reference)
    * [Skimage](https://github.com/jetxeberria/python/wiki#scikit-image-api-reference)
    * [ITK](https://github.com/jetxeberria/python/wiki#insight-segmentation-and-registration-toolkit-itk-api-reference-doxygen)
    * [SimpleITK](https://github.com/jetxeberria/python/wiki#simpleitk-api-reference-doxygen)
  * [Utilities](https://github.com/jetxeberria/python/wiki#utilities)
    * [Use of Jupyter](https://github.com/jetxeberria/python/wiki#use-of-jupyter)
  * [Modules](https://github.com/jetxeberria/python/wiki#modules)
    * [Find modules in disk](https://github.com/jetxeberria/python/wiki#find-module-in-disk)
      * [Non built-in modules](https://github.com/jetxeberria/python/wiki#non-built-in-modules)
      * [Built-in modules](https://github.com/jetxeberria/python/wiki#built-in-modules)
    * [See installed modules](https://github.com/jetxeberria/python/wiki#see-installed-modules)
    * [Environment](https://github.com/jetxeberria/python/wiki#environment)
  * [Tutorials](https://github.com/jetxeberria/python/wiki#tutorials)

____

Welcome to the python wiki!

# Python

In Python the distinction between what is the public API of a library and what are private implementation details is not always clear. The presence of underscores do mark something as private, but the absence of
underscores do not mark something as public.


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

### Docstrings
Just before a function description title (def function_name():), a short explanation can be added about that function by adding a 3 quotes paragraph.
```python
def myfunction():
    """ 
    This function is an example.
    Arguments: 
        Input: None
    Return: Returns the string 'hello' to the standard output.
    """
    print "Hello"
```

### Help
In the python interpreter type help(object_name) to see the docstrings of that function. 
For the above defined function:
```python
help(myfunction)
```
Opens a new page with the docstring contents of the function 'myfunction'
```python
> Help on function myfunction in module __main__:
> 
> myfunction()
>     This function is an example.
>     Argumentss:
>         Input: None
>     Return: Returns the string 'hello' to the standard output.
> (END)
```
To return to the interpreter press '**q**'

To see the docstrings of a module, it must be loaded in the environment, so it must be imported before calling help function
```python
from scipy import ndimage
help(ndimage.label)
```

There is also an interactive help function but doesn't seem to work well, its accessed by typing in the interpreter: 
```python
help()
```

### IPython
Interactive-Python

* Don't use IPython to save figures because of possible discrepancies between the displayed imaged and the creaeted one with *savefig*. Or %config it properly ([steps](http://ipython.readthedocs.io/en/stable/interactive/magics.html#magic-matplotlib)).

* Can run magic commands
To get the signature and docstring of any command:
```
from scipy import ndimage
ndimage.label?
> Signature: ndimage.label(input, structure=None, output=None)
> Docstring: ...
```
To get the signature and source of any command:
```
import numpy as np
np.argwhere??
> Signature: np.argwhere(a)
> Source:   
> def argwhere(a):
> ...
``` 
* Interact with BAsic SHell using the magic function ([Source](http://ipython.readthedocs.io/en/stable/interactive/magics.html#magic-system)):
```ipython
%system ls
```
Shortcut:
```ipython
%sx ls
```
Equivalent to shortcut:
```ipython
!!ls
```
Another simpler option is using the **system** command from **os** module. But you can not pass arguments to the function. 
```
import os
os.system('ls')
```
The shortcut, however, yes accepts arguments:
```
!ls ../
```
To more detailed process, check **subprocess** module.


### System interaction
The subprocess library allows to manage operative system commands. There are several ways to use it. [See here](https://www.cyberciti.biz/faq/python-execute-unix-linux-command-examples/)
```
import subprocess
p = subprocess.Popen(["ls", "-l", "/etc/resolv.conf"], stdout=subprocess.PIPE)
output, err = p.communicate()
print "*** Running ls -l command ***\n", output
```
```
Output:
> *** Running ls -l command ***
> -rw-r--r-- 1 root root 157 Nov  7 15:06 /etc/resolv.conf
```

### Printing Hacks
To print special unicode characters, find the code in internet and it can be printed directly
```
text = u'2 \u00B1 1'
Output:
2 (+-) 1
```
But if it pass through the str() function, it needs to be explicitly advised the encoding
```
text = '2 {simbol} 1'.format(simbol=u'\u00B1'.encode('utf-8'))
Output:
2 (+-) 1
```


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
SciPy is organized into subpackages covering different scientific computing domains.  These are summarized in the following table:

| Subpackage | Description |
| ---------- | ----------- |
| cluster | Clustering algorithms |
| constants | Physical and mathematical constants | 
| fftpack | Fast Fourier Transform routines | 
| integrate | Integration and ordinary differential equation solvers |
| interpolate | Interpolation and smoothing splines | 
| io | Input and Output | 
| linalg | Linear algebra |
| ndimage | N-dimensional image processing |
| odr | Orthogonal distance regression |
| optimize | Optimization and root-finding routines | 
| signal | Signal processing | 
| sparse | Sparse matrices and associated routines | 
| spatial | Spatial data structures and algorithms |
| special | Special functions |
| stats | Statistical distributions and functions |

SciPy sub-packages must be imported separately:
```python
from scipy import linalg, optimize
```
Every submodule listed below is public.  That means that these submodules are unlikely to be renamed or changed in an incompatible way:

- scipy.cluster  
  - vq
  - hierarchy
- scipy.constants
- scipy.fftpack
- scipy.integrate
- scipy.interpolate
- scipy.io
  - arff
  - harwell_boeing
  - idl
  - matlab
  - netcdf
  - wavfile
- scipy.linalg
  - scipy.linalg.blas
  - scipy.linalg.cython_blas
  - scipy.linalg.lapack
  - scipy.linalg.cython_lapack
  - scipy.linalg.interpolative
- scipy.misc
- scipy.ndimage
- scipy.odr
- scipy.optimize
- scipy.signal
- scipy.sparse
  - linalg
  - csgraph
- scipy.spatial
  - distance
- scipy.special
- scipy.stats
  - distributions
  - mstats

#### Matplotlib. [API Reference](https://matplotlib.org/api/index.html)
- [Pyplot examples](https://matplotlib.org/examples/pylab_examples/subplots_demo.html)

- Pyplot, start suggested configuration
```python
from matplotlib import pyplot as plt
plt.rcParams["image.interpolation"] = "none"
plt.rcParams["image.cmap"] = "gray"
```
- Load image
```
from matplotlib import image as mpimg
img = mpimg.imread(filename)
```
Show loaded image
```
from matplotlib import pyplot as plt
plt.imshow(img)
plt.show()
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

* Save a image to a file
The plots that are constructed are stored in a buffer that is clear once some specific methods are called such as plt.show() or plt.savefig(). Then, if you want to save the image in a file, you must avoid previously calling plt.show() method 
```python
plt.savefig("/path/to/file")
```
Result of the previous execution after saving the file and uploading it to git:

![Image2](https://github.com/jetxeberria/python/blob/master/image2.jpg)


* Direct saving: Save an image directly, without making a plot, just saving the array  
```python
from matplotlib import image as img
linear_seq = np.linspace(0, 1, 2500).reshape((50,50))
img.imsave("name.png", linear_seq)
```

#### Numpy. [API Reference](https://docs.scipy.org/doc/numpy-1.13.0/reference/index.html)
Easy treatment of arrays
- **numpy.array**: To create arrays
```python
import numpy as np
my_array = np.array([[False, True],[True, False]], dtype=bool)
```

- **numpy.set_printoptions**: To show full arrays
```python
import numpy as np
np.set_printoptions(threshold=numpy.nan)
```
Restore default config:
```python
import numpy as np
np.set_printoptions(threshold=1000)
```
- **numpy.set_printoptions**: To show values with given precision, and without scientific notation for small values.
```python
import numpy as np
np.set_printoptions(precision=3, suppress=True)
mymatrix = np.random.randn(4, 4)
print mymatrix
```
```
Output:
[[ 0.063 -0.532  1.654 -0.197]
 [ 0.855  0.584  1.386  0.644]
 [-1.576  0.033  0.628  1.396]
 [ 0.343  1.116  0.661  0.367]]
```

- **numpy.info**: To get help. A numpy/scipy-specific help system. Some ufunc (Universal Function) modules are written in C and thus are not accessible by the python's help function.

```python
import numpy as np
np.info(np.asarray)
```

- **numpy.unique**: To count the number of elements of each value in an array
```python
import numpy as np
my_array = np.array([[1, 2, 4, 5, 6],[3, 5, 3, 2, 7],[1, 4, 6, 2, 9]])
unique, counts = np.unique(my_array, return_counts=True)
print np.asarray((unique, counts)).T
```
```python
Output:
> unique:  [1 2 3 4 5 6 7 9]
> counts:  [2 3 2 2 2 2 1 1]
```
Note: The numpy.unique command only works for regular ndarrays
- **numpy.asarray**: Manage lists as arrays and transpose it to a better view (from the previous example).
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
Now it can be easy to suppress that section of the sequence.
```python
modified_seq = linear_seq
modified_seq[initial_seq]=0
```
And plot it using *matplotlib*:
```python
fig, (ax0, ax1) = plt.subplots(1,2)
ax0.imshow(linear_seq)
ax0.set_title("linear sequence")
ax1.imshow(modified_seq)
ax1.set_title("init seq removed")
```

![Generated image](https://github.com/jetxeberria/python/blob/master/image.jpg)


### Scikit-image. [API Reference](http://scikit-image.org/docs/dev/api/api.html)
Provides a bunch of tools to manipulate pictures

### Insight Segmentation and Registration Toolkit (ITK). [API Reference (Doxygen)](https://itk.org/Doxygen413/html/index.html)
[https://itk.org/](https://itk.org/)
[Software Guide](https://itk.org/ItkSoftwareGuide.pdf)
Medical image processing. Based on C++, to use it with python there are two options:

- WrapITK: It is simply a step configuring the *cmake* in the building process of the ITK library from source.
  - Access to the real ITK library functions.
  - Complex syntax
  - Complex installation
[steps](https://itk.org/Wiki/ITK/WrapITKInstallLinux)

- SimpleITK: It is a library on top of ITK that simplifies its use. Allows the usage with interpreted languages.
  - Accommodation of ITK library functions.
  - Easy syntax
  - Installation with Package Installation for Python (pip)
[steps](http://www.simpleitk.org/SimpleITK/resources/software.html):

Type in terminal:
```
python -m pip install SimpleITK
```
Also valid to SimpleITK: [Convert ITK Data Structures to Numpy Arrays](https://blog.kitware.com/convert-itk-data-structures-to-numpy-arrays/)

### SimpleITK. [API Reference (Doxygen)](https://itk.org/SimpleITKDoxygen/html/)
[http://www.simpleitk.org/](http://www.simpleitk.org/)
Library on top of ITK that simplifies its use. Allows the usage with interpreted languages.
Useful material in the [Documentation section](http://www.simpleitk.org/SimpleITK/help/documentation.html):
  * [Getting Started](https://itk.org/Wiki/SimpleITK/GettingStarted)
  * [Educational Notebooks](http://insightsoftwareconsortium.github.io/SimpleITK-Notebooks/)

The common function of SimpleITK **Show** uses by default the program ImageJ to picture the images. To change the program and the extension of the output file export two environment variables in the linux terminal session:
```
export SITK_SHOW_EXTENSION=".png"
export SITK_SHOW_COMMAND="/path/to/command"
```
I have downloaded the program Fiji (Fiji is just ImageJ) and updated it to ImageJ2, however, this program is portable, and is not installed in the computer, so the command is not found in the normal binary searching paths. 
```
export SITK_SHOW_EXTENSION=".png"
export SITK_SHOW_COMMAND="/path/to/command"
```
Alternatively, command path can be included in the PATH environment variable, but at least command name must be updated in the SITK_SHOW_COMMAND environment variable.
```
export PATH=${PATH}:${HOME}/Documents/Programs/fiji/Fiji.app/
export SITK_SHOW_COMMAND="ImageJ-linux64"
```
To set this two environment variables by default it is needed to modify the .bashrc file appending them.

To override the default display applications for only color or 3d images, there are the SITK_SHOW_COLOR_COMMAND and SITK_SHOW_3D_COMMAND environment variables. 

Recommended:
```
SITK_SHOW_COMMAND="/usr/bin/eog"
```

* SimpleITK image to Numpy Array:  
```
import SimpleITK as sitk
input_fname = "/path/to/image.png"
reader = sitk.ImageFileReader()
reader.SetFileName(input_fname)
fname = reader.GetFileName()
image = reader.Execute()
image = sitk.GetArrayFromImage(image_sitk)
```

## Utilities

### Use of Jupyter
* Used to create notebooks that mix code and text in an interactive mode, based on *Ipython*.
To execute it, go to the directory where the notebooks (.ipynb) are stored and type:
```
jupyter notebook
```

Automatically there is gonna be opened a web page with the contents of that directory and the notebooks there present will become interactive notebook.

* Functions help: Place the cursor in a function and press "**Shift + Tab**"
  * 1 press - Inline explanation
  * 2 press - Inline extended explanation
  * 4 press - In document full explanation

* Can execute inline functions. In a terminal-based ipython running it is not possible to run this command as it is not capable of showing images.([Stackoverflow](https://stackoverflow.com/questions/42616768/matplotlib-inline-doesnt-work-on-ipython-and-jupyter-console))

```python
%matplotlib inline
```

* Include environment variables [Source](https://stackoverflow.com/questions/37890898/how-to-set-env-variable-in-jupyter-notebook)
  * Second answer probed, bash father process environment doesn't change.

### Slicer
Program to visualice and treatment of 3d medical images.
[Tutorial](https://www.slicer.org/wiki/Documentation/4.8/Training)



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

### See installed modules
In Ipython:
```
sorted(["%s==%s" % (i.key, i.version) for i in pip.get_installed_distributions()])
```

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

___
[Go up](https://github.com/jetxeberria/python/wiki)