
# Jupyter Notebook and NumPy introduction

Jupyter notebook is often used by data scientists who work in Python. It is loosely based on Mathematica and combines code, text and visual output in one page.

## Basic Jupyter Notebook commands

Some relevant short cuts:
* ```SHIFT + ENTER``` executes 1 block of code called a cell
* Tab-completion is omnipresent after the import of a package has been executed
* ```SHIFT + TAB``` gives you extra information on what parameters a function takes
* Repeating ```SHIFT + TAB``` multiple times gives you even more information

To get used to these short cuts try them out on the cell below.


```python
print('Hello world!')
print(range(5))
```

    Hello world!
    range(0, 5)


## Imports

In Python you need to import tools to be able to use them. In this workshop we will mainly use the numpy toolbox and you can import it like this:


```python
import numpy as np
```

## Parts to be implemented

In cells like the following example you are expected to implement some code. The remainder of the tutorial won't work if you skip these.

Sometimes assertions are added as a check.


```python
# To proceed, implement the missing code, and remove the 'raise NotImplementedException()'
three = 3
assert three == 3
```

## Numpy arrays

We'll be working often with numpy arrays so here's a short introduction. 
[`np.array()`](https://docs.scipy.org/doc/numpy-1.10.1/reference/generated/numpy.array.html) create a new array.


```python
import numpy as np

# This is a two-dimensional numpy array:
arr = np.array([[1,2,3,4],[5,6,7,8]])
print(arr)

# The shape is a tuple describing the size of each dimension
print("shape=" + str(arr.shape))

# Elements are selected by specifying two indices, counting from 0
print("arr[1][3] = %d" % arr[1][3])
print("arr[1][3] = %d" % arr[0][0])

print()
# This is a three-dimensional numpy array
arr3 = np.array([[[1, 2, 3, 4], [5, 6, 7, 8]], [[9, 10, 11, 12], [13, 14, 15, 16]]])
print(arr3)

print()
print("shape=" + str(arr3.shape))

# Elements in a three dimensional array are selected by specifying three indices, counting from 0
print(arr3[1][0][2])
```

    [[1 2 3 4]
     [5 6 7 8]]
    shape=(2, 4)
    arr[1][3] = 8
    arr[1][3] = 1
    
    [[[ 1  2  3  4]
      [ 5  6  7  8]]
    
     [[ 9 10 11 12]
      [13 14 15 16]]]
    
    shape=(2, 2, 4)
    11



```python
x = np.array([1.,2.,3.])
y = np.array([4.,5.,6.])

print(x + y)
print(x - y)
print(x * y)
print(x / y)
```

    [5. 7. 9.]
    [-3. -3. -3.]
    [ 4. 10. 18.]
    [0.25 0.4  0.5 ]


## Numpy reshape

[`np.reshape()`](https://docs.scipy.org/doc/numpy-1.10.1/reference/generated/numpy.reshape.html) 
Gives a new shape to an array without changing its data.


```python
# The numpy reshape method allows one to change the shape of an array, while keeping the underlying data.
# One can leave one dimension unspecified by passing -1, it will be determined from the size of the data.

print("Original array:")
print(arr)

print()
print("As 4x2 matrix")
print(np.reshape(arr, (4,2)))

print()
print("As 8x1 matrix")
print(np.reshape(arr, (-1,1)))

print()
print("As 2x2x2 array")
print(np.reshape(arr, (2,2,-1)))
```

    Original array:
    [[1 2 3 4]
     [5 6 7 8]]
    
    As 4x2 matrix
    [[1 2]
     [3 4]
     [5 6]
     [7 8]]
    
    As 8x1 matrix
    [[1]
     [2]
     [3]
     [4]
     [5]
     [6]
     [7]
     [8]]
    
    As 2x2x2 array
    [[[1 2]
      [3 4]]
    
     [[5 6]
      [7 8]]]


## Numpy max

[`np.reshape()`](https://docs.scipy.org/doc/numpy-1.10.1/reference/generated/numpy.ma.max.html) 
Return the maximum along a given axis.


```python
# the numpy sum, mean min and max can be used to calculate aggregates across any axis
table = np.array([[10.9, 12.1, 15.2, 7.3], [3.9, 1.2, 34.6, 8.3], [1.9, 23.3, 1.2, 3.7]])
print(table)

# Calculating the maximum across the first axis (=0).
max0 = np.max(table, axis=0)
# Calculating the maximum across the second axis (=1).
max1 = np.max(table, axis=1)
# Calculating the overall maximum.
max_overall = np.max(table)

print("Maximum over the rows of the table = " + str(max0))
print("Maximum over the columns of the table = " + str(max1))
print("Overall maximum of the table = " + str(max_overall))
```

    [[10.9 12.1 15.2  7.3]
     [ 3.9  1.2 34.6  8.3]
     [ 1.9 23.3  1.2  3.7]]
    Maximum over the rows of the table = [10.9 23.3 34.6  8.3]
    Maximum over the columns of the table = [15.2 34.6 23.3]
    Overall maximum of the table = 34.6


## Data plotting
We use matplotlib.pyplot to make various types of plots


```python
import matplotlib.pyplot as plt
```

A basic plot a list of values:


```python
plt.plot([7.3, 8.2, 1.2, 3.2, 9.1, 1.5, -2])
plt.show()
```


![output_16_0](https://user-images.githubusercontent.com/4298268/49670040-8f702d80-fa63-11e8-9b26-7632c5e42ac0.png)


Plotting a list of X and Y values:


```python
plt.plot([100.0, 110.0, 120.0, 130.0, 140.0, 150.0],[2.3, 8.1, 9.3, 9.7, 9.8, 20.0])
plt.show()
```


![output_18_0](https://user-images.githubusercontent.com/4298268/49669927-3b654900-fa63-11e8-9ab1-50e40ba9456b.png)

Using mathematical functions and plotting more than one line on a graph


```python
x = np.arange(0.0, 10.0, 0.1)

# Most numpy function work on arrays as well by applying the function to each element in turn
y_cos = np.cos(x)
y_sin = np.sin(x)

plt.plot(x, y_cos, x, y_sin)
plt.show()
```


![output_20_0](https://user-images.githubusercontent.com/4298268/49670008-7798a980-fa63-11e8-8d35-20e02b199409.png)


