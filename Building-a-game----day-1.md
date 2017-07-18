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




## Flask
We are using flask as our Python Web Framework. The website for Flask is [http://flask.pocoo.org/](http://flask.pocoo.org/). Flask allows you to get a web server up very quickly without needed to write lots of code first.

You can look at the documentation here - [http://flask.pocoo.org/docs/0.12/](http://flask.pocoo.org/docs/0.12/)

In order to write the game, we'll be using some special features of Flask

* [Routing](http://flask.pocoo.org/docs/0.12/quickstart/#routing) - how to deal with URLs and to extract the information that we need
* Templates - A nice way to dynamically build the web page
* Static Files - files such as images that we need to download from the server
* Session - A way to identify different users on the web site


#### Setting Up

1. You should have downloaded your mysite project from your github account to `Desktop\camp\mysite`.
1. Open atom and click on new folder and choose the `Desktop\camp\mysite` folder. e.g. ![](images/atom1.png)
2. Right click on mysite, choose "New File" and call it `flask_app.py`.
3. Paste the following code into the new file
	
	```
	from flask import Flask
	app = Flask(__name__)
	
	@app.route('/')
	def index():
	    return 'Hello World!'
	```
4. Now open your "Anaconda Prompt", can change directory to the mysite folder i.e. `cd Desktop\camp\mysite`
5. Now run the following commands
	 * `set PYTHONPATH=.` - tells python that the files that we are interested in, are sitting in the local folder (i.e. `.`)
    * `set FLASK_APP=flask_app` - this will tell flask that the `app` object can my found in the python file flask_app
    * `set FLASK_DEBUG=1` - this will tell flask to reload the server when we change a file
1. Now run the server with `flask run`, you should see output like

    ```
    (E:\Anaconda2) C:\Users\Student\Desktop\camp\mysite>flask run
	 * Serving Flask app "flask_app"
	 * Forcing debug mode on
	 * Restarting with stat
	 * Debugger is active!
	 * Debugger PIN: 785-459-492
	 * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
    ``` 
1. Open your browser to [http://127.0.0.1:5000/](http://127.0.0.1:5000/), you should see output like below. It says that your browser requested the URI `/` and also `/favicon.ico`.

    ```
    127.0.0.1 - - [18/Jul/2017 09:48:24] "GET / HTTP/1.1" 200 -
    127.0.0.1 - - [18/Jul/2017 09:48:24] "GET /favicon.ico HTTP/1.1" 404 -
    ```
1. Now change line 6 so that it now says, and SAVE THE FILE
	
	```
	@app.route('/')
	def index():
	   return 'Here is a new line!'
	```
   
   The output in the Anaconda prompt should now say
   
   ```
   * Detected change in 'C:\\Users\\Student\\Desktop\\camp\\mysite\\flask_app.py',reloading
	* Restarting with stat
 	* Debugger is active!
 	* Debugger PIN: 785-459-492
 	* Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
   ```
1. Reload the browser, you should now see the change.

_**Great - now we have flask running on your laptop and it auto reloads!!**_


#### Routing
If you read the documentation at [http://flask.pocoo.org/docs/0.12/quickstart/#routing](http://flask.pocoo.org/docs/0.12/quickstart/#routing) you will see that we specify routes to have flask behave differently depending on the different URLs.

If we want to also act on the URI "/start", we would add a new function to handle it, and above it define the decorator `@app.route('/start')`. Lets add a new function called `start` as follows

```
from flask import Flask
app = Flask(__name__)

@app.route('/')
def index():
    return 'Here is a new line!'

@app.route('/start')
def start():
    return 'Lets start a new game!'
``` 

1. save it
2. open your browser to [http://127.0.0.1:5000/start](http://127.0.0.1:5000/start), the browser should say `Lets start a new game!`
3. open your browser to [http://127.0.0.1:5000/](http://127.0.0.1:5000/) it should say `Here is a new line!`

We can also add **variables** i.e. flask can convert part of the path/route into variables so that we pass it to our function. Update `flask_app.py` so that it now says

```
from flask import Flask
app = Flask(__name__)

@app.route('/')
def index():
    return 'Here is a new line!'

@app.route('/start')
def start():
    return 'Lets start a new game!'

@app.route('/choose/<letter>')
def choose(letter):
    # show the user profile for that user
    return 'The letter you choose is %s' % letter

``` 

1. Save the following code
2. Open your browser to [http://127.0.0.1:5000/choose/a](http://127.0.0.1:5000/choose/a) the browser should say `The letter you choose is a`
3. Play with different values instead of `a` (e.g. [http://127.0.0.1:5000/choose/c](http://127.0.0.1:5000/choose/c))and see what happens.

Read the rest of the [routing](http://flask.pocoo.org/docs/0.12/quickstart/#routing) section.


#### Templates
Flask uses a library called Jinja to create templates. Templates allow us to create our HTML and enter values when the user requests the page.

Documentation -

* This is the Jinja website - [http://jinja.pocoo.org/](http://jinja.pocoo.org/)
* This describes how to build templates [http://jinja.pocoo.org/docs/2.9/templates/](http://jinja.pocoo.org/docs/2.9/templates/)

Lets start with a simple example.

1. In atom, right click on mysite, choose "New Folder" and call it "templates".
2. Right click on the "templates" folder, choose "New File" and choose "main.html". (NOTE: it may say `templates\main.html`).
3. Open the main.html file and enter the following html and save it.

	```
	<html>
	  <head><title>Title</title></head>
	  <body>
	    <h1>Welcome!</h1>
	  </body>
	</html>
	```
1. To use templates in flask, we need to import from flask the `render_template` function. Then we can use it in index(). Make the following changes and save it.

	```
	from flask import Flask, render_template
	app = Flask(__name__)
	
	@app.route('/')
	def index():
	    return render_template('main.html')
	
	@app.route('/start')
	def start():
	    return 'Lets start a new game!'
	
	@app.route('/choose/<letter>')
	def choose(letter):
	    # show the user profile for that user
	    return 'The letter you chose is %s' % letter
	```
	
1. Open your browser to [http://127.0.0.1:5000/](http://127.0.0.1:5000/), it should now say `Welcome!`.


##### Variables (Expressions)

We can pass a variable to the template, and display it using `{{ variable_name }}`. So if we change the template to be

```
<html>
  <head><title>Title</title></head>
  <body>
    <h1>{{ the_heading }}</h1>
  </body>
</html>
```

and save it, when we refresh the page, it will now show nothing.

Now lets pass a value to the template. 

```
@app.route('/')
def index():
    return render_template('main.html', the_heading="Hello")
```

Once we save it and reload the browser, it now says "Hello".

> You can pass in as many variables as you want.

##### Statements
We can also add logic to template. Suppose we want to add a new bulleted item for each item in the list.

First update `main.html` to add a list

```
<html>
  <head><title>Title</title></head>
  <body>
    <h1>{{ the_heading }}</h1>
    <ul>
      <li>item1</li>
      <li>item2</li>
      <li>item3</li>
    </ul>
  </body>
</html>
```

Now when we reload the page we see a bulleted list.

_**NOTE:**_ 

1. If we pass in a dict, rather the using python notation of `my_dict['key_name']`, we use a dot, so in Jinja it would be `{{ my_dict.key_name }}`
1. Expressions also support some functions, e.g. `{{ the_heading.upper() }}` will convert it uppercase.

![](images/bullet1.png)

Jinja supports for loops almost the same way as python. When we use logic as use `{% logic %}`. To loop over the values in a list, we do

```
{% for item in items %}
  Do something with {{ item }}.
{% endfor %}
```

Lets update the html

```
<html>
  <head><title>Title</title></head>
  <body>
    <h1>{{ the_heading }}</h1>
    <ul>
	    {% for item in items %}
       <li>{{ item }}</li>
       {% endfor %}
    </ul>
  </body>
</html>
```

So if we pass in a list, for each item in the list, it will generate a new `<li>{{ item }}</li>` line.

```
from flask import Flask, render_template
app = Flask(__name__)

@app.route('/')
def index():
    return render_template('main.html', the_heading="Hello",
            items=['a', 'second', '7', 'item4'])

@app.route('/start')
def start():
    return 'Lets start a new game!'

@app.route('/choose/<letter>')
def choose(letter):
    # show the user profile for that user
    return 'The letter you chose is %s' % letter
```

Save and reload and we get

![](images/bullet2.png)

#### Sessions
Sessions is a special feature of flask, that stores information about the user in the user's browser. This was we can tell apart different users on the web site and also keep the users state.

The classic case of using a session if to store a user's credentials when they log in.

We'll use a session in the game to store the users game state. This way when two users come to the web site, they will each have their own state.

1. We need to import `session` from flask.
2. In order for flask to use sessions, we need to create a secret key. Flask uses this to encrypt the data stored in the browser cookie.
2. We use session like a dictionary.

Lets see this in action

change flask_app.py to 

```
from flask import Flask, render_template, session
app = Flask(__name__)
app.config['SECRET_KEY'] = b'2782kjh2kjsy89211'

@app.route('/')
def index():
    return render_template('main.html', the_heading="Hello",
            items=['a', 'second', '7', 'item4'],
            session=session)

@app.route('/start')
def start():
    return 'Lets start a new game!'

@app.route('/choose/<letter>')
def choose(letter):
    # show the user profile for that user
    session['letter'] = letter
    return 'The letter you chose is %s' % letter
```

and 'main.html' to 

```
<html>
  <head><title>Title</title></head>
  <body>
    <h1>{{ the_heading }}</h1>
    <ul>
	    {% for item in items %}
       <li>{{ item }}</li>
       {% endfor %}
    </ul>
    <p>Your last choice was {{ session.letter }}
  </body>
</html>
```


1. Go to [http://127.0.0.1:5000/](http://127.0.0.1:5000/) - there should not be a saved letter.
2. Go to [http://127.0.0.1:5000/choose/a](http://127.0.0.1:5000/choose/a) and back to  [http://127.0.0.1:5000/](http://127.0.0.1:5000/) and now it should say `Your last choice was a`
3. try calling `/choose/' with other values and go back to [http://127.0.0.1:5000/](http://127.0.0.1:5000/)

What is happening is that when we go to the [http://127.0.0.1:5000/choose/a](http://127.0.0.1:5000/choose/a) it is updating the session and sending back to us as a session cookie. As we can see the line **`Set-Cookie: session=eyJsZXR0ZXIiOiJhIn0.DE9ZNA.7mDzVTBZk071Ziy3rzKAh74CGVk; HttpOnly; Path=`** it is sending back encrpyted session data.

```
The letter you choose is a
(E:\Anaconda2) C:\Users\Student>curl -v 127.0.0.1:5000/choose/a
*   Trying 127.0.0.1...
* TCP_NODELAY set
* Connected to 127.0.0.1 (127.0.0.1) port 5000 (#0)
> GET /choose/a HTTP/1.1
> Host: 127.0.0.1:5000
> User-Agent: curl/7.52.1
> Accept: */*
>
* HTTP 1.0, assume close after body
< HTTP/1.0 200 OK
< Content-Type: text/html; charset=utf-8
< Content-Length: 26
< Set-Cookie: session=eyJsZXR0ZXIiOiJhIn0.DE9ZNA.7mDzVTBZk071Ziy3rzKAh74CGVk; HttpOnly; Path=/
< Server: Werkzeug/0.12.2 Python/2.7.13
< Date: Tue, 18 Jul 2017 08:32:52 GMT
<
The letter you choose is a* Curl_http_done: called premature == 0
* Closing connection 0
```



## Deploying your app

Now we are going to update our app on github. We will save (commit) the current files and then sync them with site.

1. Open github desktop
2. make sure that `flask_app.py` and `templates\main.html` are selected.
3. In _Summary_ enter a value, such as `day1-initial`.
4. Click on 'Commit to Master'
5. Click on the Sync button in the top left corner

![](images/github1.png)

Now right click on mysite, choose on "View on Github" and github should open in your browser.

![](images/github2.png)

You should now see the new files on the web site have changed

![](images/github3.png)




## PythonAnywhere

### Create an account
1. Go to (www.pythonanywhere.com)[www.pythonanywhere.com]
1. Click on the green button "Start running Python online in less that a minute

    ![](images/pa01.png)
1. The click on the blue button "Create a beginner account"

    ![](images/pa02.png)
1. Enter a username (_**NOTE:**_ be careful you username will be used for the url username.pythonanywhere.com). Then add your email and passwords

    ![](images/pa03.png)

### Create your app

1. Click on the "Web" tab and then click on "Add a new web app"

    ![](images/pa04.png)
1. Click "Next"

    ![](images/pa05.png)
1. Click on "Flask"

    ![](images/pa06.png)
1. Click on "Python 2.7"

    ![](images/pa07.png)
1. Click "Next"

    ![](images/pa08.png)

### Pulling your project from github

1. Go to your github account (e.g. https://github.com/summer-camp/mysite) and click on the green button "Clone or Download". Make sure that the text in the window starts with `https` and click on the 'copy to clipboard' icon. This will copy the URL to the clipboard.

    ![](images/pa10.png)
1. Now go back to the pythonanywhere tab and click on "Consoles" and then "Bash".

   ![](images/pa09.png)
1. In the bash window, enter the following commands. _**NOTE:**_ use the URL that you copied, not the one below.

    ```
    mv mysite/ old_mysite
    git clone https://github.com/summer-camp1/mysite.git
    ```
    You should see something like below. 
    
    ![](images/pa11.png)
1. Once it done, click on the "Web" tab and then click on the green button "Reload camp.pythonanywhere.com"

    ![](images/pa12.png)
1. Now go to your site and see that it works.

