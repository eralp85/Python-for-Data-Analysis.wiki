# IPython: An Interactive Computing and Development Environment

You can launch IPython on the command line just like launching the regular Python
interpreter except with the _ipython_ command.

## Tab Completion
You can execute arbitrary Python statements by typing them in and pressing
<return>. When typing just a variable into IPython, it renders a string representation
of the object:
In [541]:from numpy.random import randn
In [542]: data = {i : randn() for i in range(7)}
In [543]: data


> {0: 0.6900018528091594,
>  1: 1.0015434424937888,
>  2: -0.5030873913603446,
>  3: -0.6222742250596455,
>  4: -0.9211686080130108,
>  5: -0.726213492660829,
>  6: 0.2228955458351768}

One of the major improvements over the standard Python shell is tab completion, a feature common to most interactive data analysis environments.

While entering expressions in the shell, pressing <Tab> will search the namespace for
any variables (objects, functions, etc.) matching the characters you have typed so far:

In [1]: an_apple = 27
In [2]: an_example = 42

In [3]: an<Tab>
an_apple and an_example any

In this example, note that IPython displayed both the two variables I defined as well as
the Python keyword and and built-in function any. Naturally, you can also complete
methods and attributes on any object after typing a period:

In [3]: b = [1, 2, 3]

In [4]: b.<Tab>

b.append b.extend b.insert b.remove b.sort
b.count b.index b.pop b.reverse

The same goes for modules.

## Introspection

Using a _question mark _(?) before or after a variable will display some general information about the object:

In [1]: b?
Type: list
String Form:[1, 2, 3]
Length: 3
Docstring:
list() -> new empty list
list(iterable) -> new list initialized from iterable's items

This is referred to as object introspection. 

If the object is a function or instance method,the docstring, if defined, will also be shown. Suppose we’d written the following function:

def add_numbers(a, b):

 """
 Add two numbers together
 Returns
 -------
 the_sum : type of arguments
""
 return a + b

Using _**??**_ will also show the function’s source code if possible:

## The %run Command

Any file can be run as a Python program inside the environment of your IPython session
using the %run command. Suppose you had the following simple script stored in ipy
thon_script_test.py:

def f(x, y, z):
 return (x + y) / z

a = 5
b = 6
c = 7.5
result = f(a, b, c)

This can be executed by passing the file name to %run:

In [550]: %run ipython_script_test.py


## Executing Code from the Clipboard

A quick-and-dirty way to execute code in IPython is via pasting from the clipboard.
This might seem fairly crude, but in practice it is very useful. 

For example, while developing a complex or time-consuming application, you may wish to execute a script piece by piece, pausing at each stage to examine the currently loaded data and results.

Or, you might find a code snippet on the Internet that you want to run and play around
with, but you’d rather not create a new .py file for it.

Code snippets can be pasted from the clipboard in many cases by pressing <Ctrl-Shift-V>. 

Note that it is not completely robust as this mode of pasting mimics typing each
line into IPython, and line breaks are treated as <return>. 

This means that if you paste code with an indented block and there is a blank line, IPython will think that the indented block is over. Once the next line in the block is executed, an IndentationError will be raised. For example the following code:

x = 5
y = 7

if x > 5:
 x += 1
 y = 8
will not work if simply pasted:
In [1]: x = 5
In [2]: y = 7
In [3]: if x > 5:
 ...: x += 1
 ...:
In [4]: y = 8
IndentationError: unexpected indent

If you want to paste code into IPython, try the _%paste_ and _%cpaste_ magic functions.

%paste takes whatever text is in the clipboard and executes it as a single block
in the shell:

In [6]: %paste
x = 5
y = 7
if x > 5:
 x += 1
 y = 8
## -- End pasted text --

%cpaste is similar, except that it gives you a special prompt for pasting code into:

With the %cpaste block, you have the freedom to paste as much code as you like before
executing it. You might decide to use %cpaste in order to look at the pasted code before
executing it. 

## Magic Commands

IPython has many special commands, known as “magic” commands, which are designed to faciliate common tasks and enable you to easily control the behavior of the
IPython system. 

A magic command is any command prefixed by the the percent symbol %. 

For example, you can check the execution time of any Python statement, such as a
matrix multiplication, using the %timeit magic function (which will be discussed in
more detail later):
In [554]: a = np.random.randn(100, 100)
In [555]: %timeit np.dot(a, a)
10000 loops, best of 3: 69.1 us per loop
Magic commands can be viewed as command line programs to be run within the IPython system. Many of them have additional “command line” options, which can all be
viewed (as you might expect) using ?:
In [1]: %reset?
Resets the namespace by removing all names defined by the user.
Parameters
----------
 -f : force reset without asking for confirmation.
 -s : 'Soft' reset: Only clears your namespace, leaving history intact.
 References to objects may be kept. By default (without this option),
 we do a 'hard' reset, giving you a new session and removing all
 references to objects from the current session.


Examples
--------
In [6]: a = 1
In [7]: a
Out[7]: 1
In [8]: 'a' in _ip.user_ns
Out[8]: True
In [9]: %reset -f
In [1]: 'a' in _ip.user_ns
Out[1]: False

Since IPython’s documentation is easily accessible from within the system, by typing %quickref or %magic. 
