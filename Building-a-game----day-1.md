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
1. Pop()' ing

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
### Tables
When we want to add a table to HTML we specify with the `<table>` tag and then within the table, we specify rows `<tr> ... </tr>` and within a row, we specify the table cells `<td>... </td>`. There is a special kind of cell called a header, which we use `<th>` instead of `<td>`

For example

```
<table>
<tr>
   <th>Age</th><th>Name</th><th>Year</th>
</tr>
<tr>
  <td>21</td><td>Fred</td><td>1996</td>
</tr>
<tr>
  <td>25</td><td>Fred</td><td>1992</td>
</tr>
</table>
```

would look like

<table>
<tr>
   <th>Age</th>
   <th>Name</th>
   <th>Year</th>
</tr>
<tr>
  <td>21</td>
  <td>Fred</td>
  <td>1996</td>
</tr>
<tr>
  <td>25</td>
  <td>Fred</td>
  <td>1992</td>
</tr>
</table>


We can also embed a table within a table 

```
<table>
<tr>
  <td valign="top">
    <table><tr><th>1</th><th>2</th></tr></table>
  </td>
  <td>
    <table>
       <tr><th>1</th><th>2</th></tr>
       <tr><td>3</td><td>4</td></tr>
       <tr><td>5</td><th>6</th></tr>
    </table>
  </td>
  <td valign="bottom">
    <table><tr><th>1</th><th>2</th></tr></table>
  </td>
</tr>
</table>
```

So that we get the below. 

<table>
<tr>
  <td valign="top">
    <table><tr><th>1</th><th>2</th></tr></table>
  </td>
  <td>
    <table>
       <tr><th>1</th><th>2</th></tr>
       <tr><td>3</td><td>4</td></tr>
       <tr><td>5</td><th>6</th></tr>
    </table>
  </td>
  <td valign="bottom">
    <table><tr><th>1</th><th>2</th></tr></table>
  </td>
</tr>
</table>

Note

1. that in the `<td>` or `<th>` we can define the vertical alignment (`valign`) to be `top` or `bottom`.
1. we can also specify the `width` of a cell in pixels e.g. `<td width=50>`.

For more information see [https://www.w3schools.com/tags/tag_table.asp](https://www.w3schools.com/tags/tag_table.asp)

### Font
We can use the `<font>` tag to override the font size, color and other options. You can see the full set of options here [https://www.w3schools.com/tags/tag_font.asp](https://www.w3schools.com/tags/tag_font.asp)

**_Examples:_**

* Set color red `<font color="red">sample text</font>` - <font color="red">sample text</font>
* Set the font size to be 12 pixels `<font size=10>sample text</font>` - <font size=10>sample text</font>
* `<font size=10 color="green">sample text</font>` - <font size=10 color="green">sample text</font>
