In the first week we learned the basic syntax of Python.

## Getting set up
* If you have a Mac, you have Python. If you have Windows, you don't. But in either case, I recommend installing the latest version of Python 2.x: [http://python.org/download/]. This way, you'll also have "IDLE", an "integrated development environment" (IDE) for Python that makes it easy to write and execute Python code interactively.
* Boot up IDLE.

## Say hello
It's tradition that your first program in a new language says hello to the world. Type into IDLE:
```python
>>> print "hello world"
hello world
```

## Variables
Use the "=" operator to _assign_ values to variables.
```python
>>> a = 5
>>> b = 3
>>> print a + b
8
```

Use the "==" operator to _test the equality_ of variables. (And "!=" to test their inequality.)
```python
>>> a == 5    # is a equal to 5?
True
>>> a == 3
False
>>> a != 3    # is a not equal to 3?
True
```


## Primitive data types
Primitive types of data include integers and strings, but also floats. A primitive type of data is atomistic, and not made up of other types.
* **Integers** are self-explanatory.
```python
>>> 5 - 3
2
```
* **Floats** are floating-point decimal numbers (the computer's way of representing a Real number).
```python
>>> 3.1 == 3
False
>>> 3.0 == 3
True
```
* **Strings** are anything made up of graphemes, including numbers. The string "10" is distinct from the integer 10.
```python
>>> print "This is a string. 12345."
This is a string. 12345.
>>> "10" == 10
False
```
* **Boolean** values are Truth and Falsity themselves.
```python
>> True == False
False
>> True != False
True
```

## Non-primitive data types
There are two main types of data that are non-primitive, i.e. composed of primitive types: lists and dictionaries.
* **Lists** are sequences of data. They are as useful and as generalizable as the word implies: lists can list files in a directory, words in a text, nodes in a graph, anything. Lists preserve the order of their elements.
```python
>>> my_list = [1, 2, "red", "blue"]
>>> print my_list
[1, 2, 'red', 'blue']
>>> print my_list[0]  # print the first item in the list
1
>>> print my_list[1]  # print the second item in the list
2
>>> print my_list[-1]  # print the last item in the list
'blue'
>>> print my_list[-2]  # print the second-to-last item in the list
'red'
>>> print my_list[0:2] # print a sub-list starting at element 0, and ending at element 2 but without including it
[0, 1]
>>> print my_list[-2:-1]  # print a sub-list starting at the second to last element, and ending at the last element but without including it
['red']
>>> my_list.sort()  # Lists can be sorted.
>>> print my_list
[0, 1, 'blue', 'red']  # Numbers come before strings
```
* **Dictionaries** map keys to values, such as headwords to definitions, or a word to the number of times it appears in a text. They are unsorted, as opposed to the list.
```python
>>> my_dictionary = {}
>>> my_dictionary['apple'] = 'A delicious red fruit'
>>> my_dictionary['blue'] = 'A color'
>>> print my_dictionary['apple']
'A delicious red fruit'
```

## Control flow
In every programming language, there are various ways to control the "flow" of instructions that are executed. The most common are by "choice" and by "loops":
* **Choice [If-then-(else)]** is the most basic way to control the flow of a program.
```python
>>> a = 5
>>> if a > 0:  # if a is greater than 0, run all code indented below this line
	print "a is greater than 0"
elif a==0:     # if a is not greater than 0, but is instead equal to 0...
	print "a is exactly 0"
else:          # if neither of the two above tests were true...
	print "a must be less than 0"

a is greater than 0
```
* **Loops** execute code until some condition is met. There are two basic kinds of loops in python, "for" loops and "while" loops.
```python
>>> my_list = [0, 1, "red", "blue"]
>>> for item in my_list:
	print "Here's an item in my list:",item

Here's an item in my list: 1
Here's an item in my list: 2
Here's an item in my list: blue
Here's an item in my list: red
```
```python
>>> n=0
>>> while n<10:
	print "n is now",n
	n+=1

n is now 0
n is now 1
n is now 2
n is now 3
n is now 4
n is now 5
n is now 6
n is now 7
n is now 8
n is now 9
```