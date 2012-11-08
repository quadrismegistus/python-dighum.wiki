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


## Primitive Object Types
Primitive types of data include integers and strings, but also floats.
* **Integers** are self-explanatory.
```python
>>> 5 - 3
2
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
* **Floats** are floating-point decimal numbers (the computer's way of representing a Real number).
```python
>>> 3.1 == 3
False
>>> 3.0 == 3
True
```
