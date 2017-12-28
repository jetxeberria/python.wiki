Welcome to the python wiki!

# Python

## Libraries

### Matplotlib
- [Pyplot examples](https://matplotlib.org/examples/pylab_examples/subplots_demo.html)
- Pyplot, start suggested configuration
```
plt.rcParams["image.interpolation"] = "none"
plt.rcParams["image.cmap"] = "gray"
```

- Pyplot, quit axis from a image:
```
plt.axis('off')
```

### Numpy
Easy treatment of arrays
- To create arrays
```
my_array = np.array([[False, True],[True, False]], dtype=bool)
```

- To show full arrays
```
import numpy
numpy.set_printoptions(threshold=numpy.nan)
```

## Utilities

### Use of Jupyter
Use to create notebooks that mix code and text in an interactive mode, based on Ipython.
To execute it, go to the directory where the notebooks (.ipynb) are stored and type:
```
jupyter notebook
```

Automatically there is gonna be opened a web page with the contents of that directory and the notebooks there present will become interactive notebook.

## Tutorials

* SciPy
Inspect of skimage module: [skimage-tutorials](https://github.com/scikit-image/skimage-tutorials)  
[Youtube SciPy 2015](https://www.youtube.com/watch?v=olb7R1cuzyU&t=103s)

