# CUDA 

## PyCUDA

### Installation in Anaconda

#### Open a new conda environment
```
conda create --name pycuda
```

#### Activate environment
```
conda activate pycuda
```

#### Install user developed package for Anaconda
To Python2.7:
```
 conda install -c neurokernel/label/ubuntu1604 pycuda 
```

To Python3.5:
```
 conda install -c lukepfister pycuda 
```
#### Check installation
##### Run example script
Found in [jetxeberria/python/pycuda/simpleGPUexample.py](https://github.com/jetxeberria/python/blob/master/pycuda/simpleGPUexample.py)
```
cd Documents/Studies/Informatica/Python/pycuda/
python ./simpleGPUexample.py
```
```
Output:
One wrap along GPU.
a_doubled: [[ 1.298 -3.356  1.433  4.063]
 [-2.152 -0.195 -1.838 -1.724]
 [ 2.546 -2.044  2.175  1.994]
 [-0.986  1.274  1.582  1.623]]
a: [[ 0.649 -1.678  0.717  2.032]
 [-1.076 -0.097 -0.919 -0.862]
 [ 1.273 -1.022  1.087  0.997]
 [-0.493  0.637  0.791  0.811]]
```
#### Library error?
Expected 'libcurand.so.7.5' but it's not found. Check in the Anaconda's environment for that library.
```
cd ~/Documents/Programs/anaconda/anaconda2/envs/pycuda/lib
```
List the contents and check that 'libcurand.so.7.5' is not found, but 'libcurand.so.9.2' is found.
Lets do a link with name 'libcurand.so.7.5' that points to 'libcurand.so.9.2':
```
sudo ln -s libcurand.so.9.2 libcurand.so.7.5
```
It should be solved.

#### Deactivate environment
```
conda deactivate
```

#### Check that outside the Anaconda's environment the pycuda library is not found
```
python simpleGPUexample.py
```
```
Output:
Traceback (most recent call last):
  File "simpleGPUexample.py", line 1, in <module>
    import pycuda.driver as cuda
ImportError: No module named pycuda.driver
```

