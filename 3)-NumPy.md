# NumPy Basics: Arrays and Vectorized Computation

***
Here are some of the things it
provides:

* • ndarray, a fast and space-efficient multidimensional array providing vectorized
* arithmetic operations and sophisticated broadcasting capabilities
* • Standard mathematical functions for fast operations on entire arrays of data
* without having to write loops
* • Tools for reading / writing array data to disk and working with memory-mapped
* files
* • Linear algebra, random number generation, and Fourier transform capabilities
* • Tools for integrating code written in C, C++, and Fortran

The last bullet point is also one of the most important ones from an ecosystem point
of view. Because NumPy provides an easy-to-use C API, it is very easy to pass data to
external libraries written in a low-level language and also for external libraries to return data to Python as NumPy arrays. 

This feature has made Python a language of choice for wrapping legacy C/C++/Fortran codebases and giving them a dynamic and easy-to-use interface.

While NumPy by itself does not provide very much high-level data analytical functionality, having an understanding of NumPy arrays and array-oriented computing will
help you use tools like pandas much more effectively.

## The NumPy ndarray: A Multidimensional Array Object

One of the key features of NumPy is its N-dimensional array object, or ndarray, which
is a fast, flexible container for large data sets in Python. Arrays enable you to perform mathematical operations on whole blocks of data using similar syntax to the equivalent operations between scalar elements:

> In [8]: data
> Out[8]: 
> array([[ 0.9526, -0.246 , -0.8856],
>  [ 0.5639, 0.2379, 0.9104]])

> In [9]: data * 10 
> Out[9]: 
> array([[ 9.5256, -2.4601, -8.8565],  
>  [ 5.6385, 2.3794, 9.104 ]]) 

> In [10]: data + data 
> Out[10]: 
> array([[ 1.9051, -0.492 , -1.7713], 
>  [ 1.1277, 0.4759, 1.8208]])

An ndarray is a generic multidimensional container for homogeneous data; that is, all
of the elements must be the same type. 

Every array has a _shape_, a tuple indicating the size of each dimension, 
and _a dtype_, an object describing the data type of the array:

In [11]: data.shape
Out[11]: (2, 3)

In [12]: data.dtype
Out[12]: dtype('float64')

### Creating ndarrays

The easiest way to create an array is to use the **_array_** function. This accepts any sequence-like object (including other arrays) and produces a new NumPy array containing the passed data. 

`Note = The difference betwwen list and arrays:`

`Arrays need to be declared. Lists don't, since they are built into Python. In the examples above, you saw that lists are created by simply enclosing a sequence of elements into square brackets. Creating an array, on the other hand, requires a specific function from either the array module (i.e., array.array()) or NumPy package (i.e., numpy.array()). Because of this, lists are used more often than arrays.`
`Arrays can store data very compactly and are more efficient for storing large amounts of data.`
`Arrays are great for numerical operations; lists cannot directly handle math operations. For example, you can divide each element of an array by the same number with just one line of code. If you try the same with a list, you'll get an error.`

For example, a list is a good candidate for conversion:

**In [13]: data1 = [6, 7.5, 8, 0, 1]**

**In [14]: arr1 = np.array(data1)**

In [15]: arr1

Out[15]: array([ 6. , 7.5, 8. , 0. , 1. ])

Nested sequences, like a list of equal-length lists, will be converted into a multidimensional array:

In [16]: data2 = [[1, 2, 3, 4], [5, 6, 7, 8]]

In [17]: arr2 = np.array(data2)

In [18]: arr2

Out[18]: 
array([[1, 2, 3, 4],
 [5, 6, 7, 8]])

In [19]: arr2.ndim
Out[19]: 2

In [20]: arr2.shape
Out[20]: (2, 4)

Unless explicitly specified (more on this later), np.array tries to infer a good data type for the array that it creates.

**_arange_** is an array-valued version of the built-in Python range function:


In [26]: np.arange(15)

Out[26]: array([ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14])

_**Since NumPy is focused on numerical computing, the data type, if not specified, will in many cases be float64 (floating point).**_

### Data Types for ndarrays

The data type or dtype is a special object containing the information the ndarray needs
to interpret a chunk of memory as a particular type of data:

In [27]: arr1 = np.array([1, 2, 3], dtype=np.float64)
In [28]: arr2 = np.array([1, 2, 3], dtype=np.int32)

In [29]: arr1.dtype 
Out[29]: dtype('float64')

In [30]: arr2.dtype 
Out[30]: dtype('int32')

You can explicitly convert or cast an array from one dtype to another using ndarray’s 
**_astype_** method:

In [31]: arr = np.array([1, 2, 3, 4, 5])

In [32]: arr.dtype
Out[32]: dtype('int64')

In [33]: float_arr = arr.astype(np.float64)

In [34]: float_arr.dtype
Out[34]: dtype('float64')

If I cast some floating point numbers to be of integer dtype, the decimal part will be truncated.

**You can also use another array’s dtype attribute:

In [40]: int_array = np.arange(10)
In [41]: calibers = np.array([.22, .270, .357, .380, .44, .50], dtype=np.float64)

In [42]: int_array.astype(calibers.dtype)
Out[42]: array([ 0., 1., 2., 3., 4., 5., 6., 7., 8., 9.])

## Operations between Arrays and Scalars

Arrays are important because they enable you to express batch operations on data
without writing any for loops. This is usually called _vectorization_. 

Any arithmetic operations between equal-size arrays applies the operation elementwise:

In [45]: arr = np.array([[1., 2., 3.], [4., 5., 6.]])
In [46]: arr
Out[46]: 
  array([[ 1., 2., 3.],
         [ 4., 5., 6.]])

In [47]: arr * arr 
Out[47]: 
   array([[ 1., 4., 9.], 
         [ 16., 25., 36.]])

In [48]: arr - arr 
Out[48]:
    array([[ 0., 0., 0.], 
          [ 0., 0., 0.]])



### Basic Indexing and Slicing

there are many ways you may want to select
a subset of your data or individual elements. One-dimensional arrays are simple; on
the surface they act similarly to Python lists:

In [51]: arr = np.arange(10)

In [52]: arr
Out[52]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])

In [53]: arr[5]
Out[53]: 5

In [54]: arr[5:8]
Out[54]: array([5, 6, 7])

In [55]: arr[5:8] = 12

In [56]: arr
Out[56]: array([ 0, 1, 2, 3, 4, 12, 12, 12, 8, 9])

An important first distinction from lists is that array slices are views on the original array. This means that the data is not copied, and any modifications to the view will be reflected in the source array.

With higher dimensional arrays, you have many more options. In a two-dimensional
array, the elements at each index are no longer scalars but rather one-dimensional
arrays:

In [62]: arr2d = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

In [63]: arr2d[2]
Out[63]: array([7, 8, 9])

Thus, individual elements can be accessed recursively. But that is a bit too much work,
so you can pass a comma-separated list of indices to select individual elements. So these are equivalent:

In [64]: arr2d[0][2]
Out[64]: 3

In [65]: arr2d[0, 2]
Out[65]: 3

In multidimensional arrays, if you omit later indices, the returned object will be a lower-dimensional ndarray consisting of all the data along the higher dimensions. So in the 2 × 2 × 3 array arr3d

In [66]: arr3d = np.array([[[1, 2, 3], [4, 5, 6]], [[7, 8, 9], [10, 11, 12]]])
In [67]: arr3d
Out[67]: 
array([[[ 1, 2, 3],
        [ 4, 5, 6]],
       [[ 7, 8, 9],
        [10, 11, 12]]])

arr3d[0] is a 2 × 3 array:

In [68]: arr3d[0]
Out[68]: 
array([[1, 2, 3],
       [4, 5, 6]])

Both scalar values and arrays can be assigned to arr3d[0]:

In [69]: old_values = arr3d[0].copy()

In [70]: arr3d[0] = 42

In [71]: arr3d
Out[71]: 
array([[[42, 42, 42],
        [42, 42, 42]],
       [[ 7, 8, 9],
        [10, 11, 12]]])

In [72]: arr3d[0] = old_values

In [73]: arr3d

Out[73]: 
  array([[[ 1, 2, 3],
          [ 4, 5, 6]],
         [[ 7, 8, 9],
         [10, 11, 12]]])

Indicing is done with comma, slicing is done with[].

In[99] arr3d[0][1][0] --> slicing
Out[99]: 4
In[100] arr3d[0,1,0] --> indicing
Out[100]: 4

### Indexing with slices 

Like one-dimensional objects such as Python lists, ndarrays can be sliced using the
familiar syntax:
In [75]: arr[1:6]
Out[75]: array([ 1, 2, 3, 4, 64])

Higher dimensional objects give you more options as you can slice one or more axes
and also mix integers. Consider the 2D array above, arr2d. Slicing this array is a bit
different:

In [76]: arr2d  
Out[76]: array([[1, 2, 3],  
                [4, 5, 6], 
                [7, 8, 9]])

In [77]:arr2d[:2]
Out[77]: array([[1, 2, 3],
                [4, 5, 6]])

As you can see, it has sliced along axis 0, the first axis. A slice, therefore, selects a range of elements along an axis. You can pass multiple slices just like you can pass multiple indexes:

In [78]: arr2d[:2, 1:]

Out[78]: 
         array([[2, 3],
                [5, 6]])

Note that a colon by itself means to take the entire axis, so you can slice only higher dimensional axes by doing:

In [81]: arr2d[:, :1]
Out[81]: 
        array([[1],
               [4],
               [7]])

### _**Boolean Indexing**_

Let’s consider an example where we have some data in an array and an array of names
with duplicates. I’m going to use here the randn function in numpy.random to generate
some random normally distributed data:
In [83]: names = np.array(['Bob', 'Joe', 'Will', 'Bob', 'Will', 'Joe', 'Joe'])

In [84]: data = randn(7, 4)

In [85]: names

Out[85]: 
      array(['Bob', 'Joe', 'Will', 'Bob', 'Will', 'Joe', 'Joe'])

In [86]: data
Out[86]: 
array([[-0.048 , 0.5433, -0.2349, 1.2792],
       [-0.268 , 0.5465, 0.0939, -2.0445],
       [-0.047 , -2.026 , 0.7719, 0.3103],
       [ 2.1452, 0.8799, -0.0523, 0.0672],
       [-1.0023, -0.1698, 1.1503, 1.7289],
       [ 0.1913, 0.4544, 0.4519, 0.5535],
       [ 0.5994, 0.8174, -0.9297, -1.2564]])

Suppose each name corresponds to a row in the data array. If we wanted to select all
the rows with corresponding name 'Bob'. 

Like arithmetic operations, comparisons (such as ==) with arrays are also vectorized. 

Thus, comparing names with the string 'Bob' yields a boolean array:

In [87]: names == 'Bob'
Out[87]: array([ True, False, False, True, False, False, False], dtype=bool)

This boolean array can be passed when indexing the array:


In [88]: data[names == 'Bob']
Out[88]: 
array([[-0.048 , 0.5433, -0.2349, 1.2792],
       [ 2.1452, 0.8799, -0.0523, 0.0672]])


The boolean array must be of the same length as the axis it’s indexing. You can even
mix and match boolean arrays with slices or integers (or sequences of integers, more
on this later):
In [89]: data[names == 'Bob', 2:]
Out[89]: 
array([[-0.2349, 1.2792], 
       [-0.0523, 0.0672]])

In [90]: data[names == 'Bob', 3]
Out[90]: array([ 1.2792, 0.0672])

**_To select everything but 'Bob', you can either use != or negate the condition using -:_**

In [91]: names != 'Bob'
Out[91]: array([False, True, True, False, True, True, True], dtype=bool)

In [92]: data[-(names == 'Bob')]
Out[92]: 
       array([[-0.268 , 0.5465, 0.0939, -2.0445],
              [-0.047 , -2.026 , 0.7719, 0.3103],
              [-1.0023, -0.1698, 1.1503, 1.7289],
              [ 0.1913, 0.4544, 0.4519, 0.5535],
              [ 0.5994, 0.8174, -0.9297, -1.2564]])

**_Selecting two of the three names to combine multiple boolean conditions, use boolean_**_arithmetic operators like **&** (and) and **|** (or):_**

In [93]: mask = (names == 'Bob') | (names == 'Will')

In [94]: mask
Out[94]: array([True, False, True, True, True, False, False], dtype=bool)

In [95]: data[mask]
Out[95]: 
    array([[-0.048 , 0.5433, -0.2349, 1.2792],
          [-0.047 , -2.026 , 0.7719, 0.3103],
          [ 2.1452, 0.8799, -0.0523, 0.0672],
          [-1.0023, -0.1698, 1.1503, 1.7289]])

Selecting data from an array by boolean indexing always creates a copy of the data,
even if the returned array is unchanged. The Python keywords and and or do not work with boolean arrays.


Setting values with boolean arrays works in a common-sense way. To set all of the
negative values in data to 0 we need only do:

In [96]: data[data < 0] = 0

In [97]: data
Out[97]: 
array([[ 0. , 0.5433, 0. , 1.2792],
      [ 0. , 0.5465, 0.0939, 0. ],
      [ 0. , 0. , 0.7719, 0.3103],
      [ 2.1452, 0.8799, 0. , 0.0672],
      [ 0. , 0. , 1.1503, 1.7289],
      [ 0.1913, 0.4544, 0.4519, 0.5535],
      [ 0.5994, 0.8174, 0. , 0. ]])


### Fancy Indexing

Fancy indexing is a term adopted by NumPy to describe indexing using integer arrays.

In [102]: arr

Out[102]: 

array([[ 0., 0., 0., 0.],
 [ 1., 1., 1., 1.],
 [ 2., 2., 2., 2.],
 [ 3., 3., 3., 3.],
 [ 4., 4., 4., 4.],
 [ 5., 5., 5., 5.],
 [ 6., 6., 6., 6.],
 [ 7., 7., 7., 7.]])

To select out a subset of the rows in a particular order, you can simply pass a list or
ndarray of integers specifying the desired order:

In [103]: arr[[4, 3, 0, 6]]

Out[103]: 

array([[ 4., 4., 4., 4.],
 [ 3., 3., 3., 3.],
 [ 0., 0., 0., 0.],
 [ 6., 6., 6., 6.]])

Passing multiple index arrays does something slightly different; it selects a 1D array of elements corresponding to each tuple of indices:

In [106]: arr

Out[106]: 
array([[ 0, 1, 2, 3],
 [ 4, 5, 6, 7],
 [ 8, 9, 10, 11],
 [12, 13, 14, 15],
 [16, 17, 18, 19],
 [20, 21, 22, 23],
 [24, 25, 26, 27],
 [28, 29, 30, 31]])

In [107]: arr[[1, 5, 7, 2], [0, 3, 1, 2]]

Out[107]: array([ 4, 23, 29, 10])

Take a moment to understand what just happened: the elements (1, 0), (5, 3), (7,
1), and (2, 2) were selected.

The behavior of fancy indexing in this case is a bit different
from what some users might have expected (myself included), which is the rectangular
region formed by selecting a subset of the matrix’s rows and columns. Here is one way
to get that:

In [108]: arr[[1, 5, 7, 2]][:, [0, 3, 1, 2]]

Out[108]: 
    array([[ 4, 7, 5, 6],
           [20, 23, 21, 22],
            [28, 31, 29, 30],
           [ 8, 11, 9, 10]])

Keep in mind that fancy indexing, unlike slicing, always copies the data into a new array.

### Transposing Arrays and Swapping Axes

Transposing is a special form of reshaping which similarly returns a view on the underlying data without copying anything. 

Arrays have the transpose method and also the special T attribute:

In [110]: arr = np.arange(15).reshape((3, 5))

In [111]: arr 

Out[111]:  
array([[ 0, 1, 2, 3, 4],  
       [ 5, 6, 7, 8, 9], 
       [10, 11, 12, 13, 14]]) 

In [112]: arr.T
Out[112]: 
 array([[ 0, 5, 10], 
        [ 1, 6, 11], 
        [ 2, 7, 12], 
        [ 3, 8, 13], 
        [ 4, 9, 14]])

Simple transposing with .T is just a special case of swapping axes. ndarray has the
method _**swapaxes**_ which takes a pair of axis numbers:

In [118]: arr 
Out[118]: 
array([[[ 0, 1, 2, 3], 
        [ 4, 5, 6, 7]], 
       [[ 8, 9, 10, 11], 
        [12, 13, 14, 15]]]) 

In [119]: arr.swapaxes(1, 2)
Out[119]:
 array([[[ 0, 4], 
         [ 1, 5], 
         [ 2, 6], 
         [ 3, 7], 

        [[ 8, 12], 
         [ 9, 13], 
         [10, 14], 
         [11, 15]]])

**swapaxes** similarly returns a view on the data without making a copy.

##  Universal Functions: Fast Element-wise Array Functions



