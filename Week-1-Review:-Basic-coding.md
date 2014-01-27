Here's what we learned last week.

Here are the four basic types of objects we'll work with.
```python
my_number = 3
my_string = "to be or not to be"
my_list = ["to", "be", "or", "not", "to", "be"]
my_dictionary = {"to":2, "be":2, "or":1, "not":1}
```

Here's how we counted the words in a text.
```python
# We start with our text as a string
text = "to be or not to be"

# We want to make it a list of words
words = text.split()   # ie, split the string at each moment of whitespace, making a list of words

# Now we want to make a dictionary of the count of each word -- ie, where to look up "be" will give back 2
counts = {}   # make an empty dictionary

# Now let's loop over each word in the list, and set an initial value of 0 for that word in the dictionary
for word in words:
    counts[word]=0

# Now let's loop over each word in the list again, this time adding 1 to its current value (which will be 0 the first time we encounter that word)
for word in words:
    counts[word]+=1

# Now we can print back the counts
print counts
```