# Building a web site.

## The Game
We are going to build a web application for the game Hangman and deploy it on pythonanythere.com

When the user first goes to the web site they will see the following screen

![start](images/start300.png)

As the user clicks on a letter

* if it _correct_ then the letter appears below
* if it _wrong_ then the hangman progresses
* the letter will disappear from the choices on the right

![](images/progress300.png)

If the user correctly chooses the letters, then they will see

Otherwise, if they loose


| WIN | LOOSE |
| ---- | ---- |
| ![](images/win300.png)    |   ![](images/loose300.png) |


# What we'll learn today.

In order to get ready, we'll first need to learn a few things

* Python dictionaries
* How to do tables in HTML and other formatting
* Flask
   * Overview
   * Matching URIs
   * Templates

## Python dictionaries
Dictionaries are like lists, but instead of indexing them with numbers, we use a key. A key can be a string or a number.

Instead of `[]` we create a dictionary use `{}` e.g.


```
my_dict = {}
```

To create a dictionary, we specify the keys and values. Like a `list`, values can be any object e.g. 

```
camper = { 'name': 'Daniel Goodman', 'laptop_type': 'Macbook', 'lanuages': ['python', 'c++', 'c', 'java', 'javascript', 'elixir'] }
```
* The key `name` has the string value `Daniel Goodman`
* The key `laptop_type` has the string value `Macbook`
* The key `languages` points to the list `['python', 'c++', 'c', 'java', 'javascript', 'elixir']`

If we want to get the content of a specific key, we use the syntax

```
>>>print camper['name']
Daniel Goodman
```

This is much simpler then a list, as we only need to remember the name of the value. If we try and access a key that does not exist, we get a `KeyError` e.g.

```
>>> print camper['city']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: 'city'
```

#### Operations
Dictionaries are _**mutable**_ i.e. they can be changed.

* If we to add a new key, or replace the value of a key, we can just index that value
```
>>> camper['city'] = 'Beit Shemesh'
>>> print camper['city']
Beit Shemesh
>>> camper['city'] = 'Jerusalem'
>>> print camper['city']
Jerusalem
```
* We can use `len` to find out how many entries in a dictionary
```
>>> len(camper)
4
```
* We can use `pop` to remove a named element from a dictionary
```
>>> camper.pop('city')
'Jerusalem'
>>> len(camper)
3
```
* `keys()` - gives us a list of all the keys in a dictionary
```
>>> camper.keys()
['laptop_type', 'name', 'lanuages']
```
* and we use `iter()` to get a list of key,value tuples, which is perfect to use in a `for` loop.
```
>>> camper.items()
[('laptop_type', 'Macbook'), ('name', 'Daniel Goodman'), ('lanuages', ['python', 'c++', 'c', 'java', 'javascript', 'elixir'])]
>>> for key, value in camper.items():
...    print "%s --> %s" % (key, value)
...
laptop_type --> Macbook
name --> Daniel Goodman
lanuages --> ['python', 'c++', 'c', 'java', 'javascript', 'elixir']
```

### When to use a Dictionary
If we just need an ordered set of items, a `list` is perfect.
If we need to refer to something by its name (or key) use a `dict`

### Exercises
In jupter notebook, test out the following


1. What is the output?

    ```
    camper = { 'name': 'Daniel Goodman', 'laptop_type': 'Macbook', 'languages': ['python', 'c++', 'c', 'java', 'javascript', 'elixir'] }
    print camper['name']
    ```

1. What happens when we run the following command `print camper['city']`. Can you understand what Python is trying to tell us?
2. Let's look at assigning a new value to a key

    ```
    camper['city'] = 'Beit Shemesh'
    print camper['city']
    camper['city'] = 'Jerusalem'
    print camper['city']
    ```
1. Poping

    ```
    print len(camper)
    print camper.keys()
    print camper.pop('city')
    print len(camper)
    print camper.keys()
    ```
1. `camper.items()`

2. Using a for loop over a dictionary

   ```
   for key, value in camper.items():
       print "%s --> %s" % (key, value)
   ```

1. And if we want to have it in sorted key order, we use the `sorted` function. Can you see the difference between this and the previous command?

   ```
   for key, value in sorted(camper.items()):
      print "%s --> %s" % (key, value)
   ```
   
## More HTML Tags