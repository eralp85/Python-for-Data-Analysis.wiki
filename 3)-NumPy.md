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

Every array has a _shape_, a tuple indicating the size of each dimension, and _a dtype_, an object describing the data type of the array:

In [11]: data.shape
Out[11]: (2, 3)

In [12]: data.dtype
Out[12]: dtype('float64')


