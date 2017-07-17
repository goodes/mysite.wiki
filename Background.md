* Background
	* What is the internet
		* Internet Addresses
		* DNS - Domain Name Service
		* Ports 
		* Special Internet Addresses
	* Commmand Prompt

* Setting up
	* Create directory
	* Create flask file


# Background
## What is the internet
### Internet Addresses
Every device that is connected to the internet has an _internet address_ or `IP Address`. IP stands for Internet Protocol. An IP address looks like `17.45.121.180` - it is 4 sets of numbers separated by a dot `.`. Each number can be from 0-255.

It is very much like an phone number with an area code. The numbers allows one computer to know where to send the data to next machine in order that it will arrive at the destination. The 4 digits, make up a 32-bit number. This gives is up to 4 billion devices. This is know as IPv4

If we open up a command shell on windows (`cmd.exe`) and run the command `ipconfig` we can see the address assigned to our machine. On linux open the terminal and use `ifconfig` instead.

```
Ethernet adapter Local Area Connection:

   Connection-specific DNS Suffix  . : localdomain
   Link-local IPv6 Address . . . . . : fe80::5141:7a2b:373a:af7%11
   IPv4 Address. . . . . . . . . . . : 172.16.209.135
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 172.16.209.2
```

In this case, we can see that the IP address of the machine is `172.16.209.135`.

We can also see that there is a _Default Gateway_ of `172.16.209.2`. When our machine wants to talk to a machine that is not connected to the same network (i.e. a machine that does not have IP between 172.16.209.1-255), it sends it to the _Default Gateway_ which is not responsible for finding where the data should go next.

##### IPv6
With so many phones and devices connected to the internet, there are not enough IPv4 addresses to support all the devices and we have almost run out. To fix this, we are beginning to use IPv6 addresses. They look like `fe80::5141:7a2b:373a:af7%11` - even though they look different, they are not that different from IPv4, just with allows a much larger number. We use hexadecimal (characters 0-9a-f) in order to allow us to write it more compactly.

You can ignore IPv6 for now.

### Domain Name Service (DNS)
Just as we can only remember a few of our friends phone numbers and we need to store them in a contacts, for the internet it is the same. Instead of having to remember IP addresses, DNS allows us to use a friendly name instead of an IP address.

When we enter a name (e.g. `goodes.pythonanywhere.com`) our machine will first lookup the name and convert it to an IP address (34.206.101.184), it will then send the packed to the IP address.

To lookup a DNS name we use the command on Windows and Linux `nslookup` e.g. 

```
>nslookup goodes.pythonanywhere.com
Server:		8.8.8.8
Address:	8.8.8.8#53

Non-authoritative answer:
Name:	goodes.pythonanywhere.com
Address: 34.206.101.184
```

In this case, our machine, went to the DNS Server at 8.8.8.8 (on yours it will be different) and it was told that the address was 34.206.101.184.

We can test if the machine is listening by using the `ping` command. Ping looks up the machine name and sends a packet to data to the machine and times how long it takes to return. On Windows it does it 4 times, on Linux it keeps going until we tell it to stop (CTRL+C).

You can see here that it took approximately 175ms, and 4 packets were sent and 4 packets were received.

```
>ping goodes.pythonanywhere.com

Pinging goodes.pythonanywhere.com [34.206.101.184] with 32 bytes of data:
Reply from 34.206.101.184: bytes=32 time=162ms TTL=128
Reply from 34.206.101.184: bytes=32 time=175ms TTL=128
Reply from 34.206.101.184: bytes=32 time=173ms TTL=128
Reply from 34.206.101.184: bytes=32 time=161ms TTL=128

Ping statistics for 34.206.101.184:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 161ms, Maximum = 175ms, Average = 167ms
```

> Try this with another server name and see how it works e.g. cnn.com or jpost.com.

### Ports
The IP Address allows us to send data to a specific machine. But how do we send it to a specific application. What if there are multiple web servers, emails servers etc running on that machine.

The answer is ports. For every IP address, we can have 65536 ports. A port is where an applications lists for data to be send. There are some well known port numbers

* Web (HTML) - 80
* Secure Web (SSL/HTTPS) - 443
* DNS Server - 53
* Mail Server - 25
* FTP Server - 20 or 21

Most the well known servers use port numbers 1 - 1024. We should avoid these when we are developing software. Higher numbers are ok to use as we will see later.

__*NOTE:*__ Sometimes you will choose a port it will already be in use on your machine. Done worry, just choose another one. 

### Special Internet Addresses
##### 127.0.0.1 / localhost
Every machine that supports IP, wether they are connected to the internet or not with **always** have a special internet address `127.0.0.1`. This address will always be available.

If you try and talk to this address, you are sending data to the machine that you are on!

In addition to the address 127.0.0.1, typically you can also use the DNS name `localhost`.

When you are developing on your local machine, you can use 127.0.0.1 or localhost to talk to your server.

## Command Prompt

When we create the server, we will need to be able to use the command prompt in order to run special commands and create folders that we need.

To get to the command prompt in Windows, click on the start button and then in the `Search for programs and files` type `cmd.exe`.

![](images/start1.png)

**NOTE:** Since we are using Anaconda, to get a command prompt with the Python environment click on All Programs >> Anaconda (64-bit) >> Anaconda Prompt.


#### Windows
* `cd` - changes a directory. Use `TAB` to autocomplete. (e.g. `cd DIRNAME`)
	* you can use the TAB key to autocomplete the name as you start typing it.
	* if you use `..` it will take you to the folder above. 
* `dir` - lists all the files in the directory
* `mkdir` - makes a new directory (e.g. `mkdir DIRNAME`) 
* `copy` - copies a file (e.g. `copy SRC_FILE DEST_FILE`) - on linux `cp`
* `del` - deletes the file (e.g. `del FILENAME`) - on linux `rm`
* `rmdir` - deletes the directory (e.g. `rmdir DIRNAME`) 
* `move` - moves a file or renames it (e.g. `move FILENAME NEWFOLDER`) - on linux `mv`

Make a folder in Desktop called week3
Open the `Anaconda Prompt` (All Programs >> Anaconda (64-bit) >> Anaconda Prompt)


# Setting Up

## Create the project directory

Now using the commands above. go to `Desktop`, create a folder called `week3`, go to that folder, and create a folder called `day1`, go to that folder and create 2 folders called `templates` and `static`.

```
(E:\Anaconda2) C:\Users\Student>cd Desktop
(E:\Anaconda2) C:\Users\Student\Desktop>mkdir camp
(E:\Anaconda2) C:\Users\Student\Desktop>cd camp
(E:\Anaconda2) C:\Users\Student\Desktop\camp>mkdir week3
(E:\Anaconda2) C:\Users\Student\Desktop\camp>cd week3
(E:\Anaconda2) C:\Users\Student\Desktop\camp\week3>mkdir templates
(E:\Anaconda2) C:\Users\Student\Desktop\camp\week3>mkdir static
(E:\Anaconda2) C:\Users\Student\Desktop\camp\week3>dir
 Volume in drive C has no label.
 Volume Serial Number is 70CA-0291

 Directory of C:\Users\Student\Desktop\week3\day1

07/16/2017  12:05 AM    <DIR>          .
07/16/2017  12:05 AM    <DIR>          ..
07/16/2017  12:05 AM    <DIR>          static
07/16/2017  12:05 AM    <DIR>          templates
               0 File(s)              0 bytes
               4 Dir(s)   1,699,336,192 bytes free
```


## Initial App
1. In Spyder, copy the following code and then save the file in your Desktop\camp\week3 folder and call it `hello.py`

    ```
    from flask import Flask
       app = Flask(__name__)
    
       @app.route('/')
       def hello_world():
          return 'Hello, World!'
    
       if __name__ == "__main__":
           app.run()
    ```
1. Run it - the console should say

   ```
   >>> runfile('C:/Users/Student/Desktop/camp/week3/hello.py', wdir='C:/Users/Student/Desktop/camp/week3')
   * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
   ```

1. Open your browser to `http://localhost:5000/` and should see 

    ![](images/hello1.png)


You have successfully created and run your own web server. Now lets see how the Web works.


# The World Wide Web
The World Wide Wed was invented by Tim Berners-Lee in 1989 when he was working at CERN. The goal was design a system where information could be easily shared and viewed on all machines regardless of the type of the machine.

In the end he defined the following three elements

* **HTML** (HyperText Markup Language) - This defines how the page should be displayed by the browser.
* **URI** (Uniform Resource Identifier) - This defines a type of address that allows us to specify which server and which resource (e.g. page) we want to receive. This is also called a `URL`.
* **HTTP** (HyperText Transfer Protocol) - This defines how the browser will talk to the server (i.e. protocol) that the URI points to.

_**HyperText**_ means that it supports linking between documents, called hyperlinks.

### URI/URL
The URL (Universal Resource Locator) is how we specify the protocol, server, port and URI of we what we want.

The format is  `PROTOCOL://SERVER[:PORT]URI`. For HTTP an example would

`http://my.server.com/files/file1.html` where

* `http` is the protocol and defines a default port of 80
* `my.server.com` is the DNS name of the server.
* as we did not define a port, we will use the default port of 80
* `/files/file1.html` is the URI and that is the path to the resource that we want.

`https://my.server.com:5000/` where

* `http` is the protocol and defines a default port of 80
* `my.server.com` is the DNS name of the server.
* `:5000` says to use port 5000 instead of the default 80
* `/` is the URI and that is the path to the resource that we want.


### HTTP
HTTP defines how the browser will talk to the server. 

### HTML

HTML is a special document that browsers know how to display. Markup means that it includes special information that describes how the text should be displayed.

Markup in HTML is defined using `tags` or `elements`. Tags are special codes that are surrounded by a starting `<` and ending `>` . Typically we have an opening tag e.g. `<tag>`, something in between and then a closing tag `</tag>`, _note_ the `/` in the closing tag.

An HTML document is defined by an `<html>` tag. Inside the document we have a `<head>` and `<body>` section. The head contains all the information about the document and the body contains all the text to display. A simple HTML document would be

```
<html>
  <head></head>
  <body>
     <p>Hello World!!<p>
  </body>
</html>
```

> In Spyder, open a new file and copy the above text into it. Save it in the `/Desktop/camp/week3/templates` folder and call it `hello.html`.
> 
> Using Windows Explorer, go to that folder (/Desktop/camp/week3/templates), double click on hello.html - it should open in a new tab in your browser. You should see `Hello World!!` in the browser window.

In the head section we can add a tag called `<title>` - when we set this, it will change the text in the browser tab.

```
<html>
  <head>
  	<title>Here is the title of the page</title>
  </head>
  <body>
     <p>Hello World!!<p>
  </body>
</html>
```
> Save the file and then hit `F5` (or CTRL+R) to refresh your browser. The text in the tab or the top of the browser should change to `Here is the title of the page`

Within the body, we can use some of the following tags

* `<h1>..</h1>` - make the text Heading 1 style
* `<h2>..</h2>` - make the text Heading 2 style
* `<h3>..</h3>` - make the text Heading 3 style
* `<h4>..</h4>` - make the text Heading 5 style
* `<h5>..</h5>` - make the text Heading 5 style
* `<h6>..</h6>` - make the text Heading 6 style
* `<p>...</p>` - defines a paragraph
* `<strong>..</strong>` - make the text bold
* `<font color="red">...</font>` - make the text red
* `<em>..</em>` - emphasis the text i.e. makes the text italics
* `<img src="URI_OF_IMAGE">` - insert an image located at URI_OF_IMAGE
* `<a href="LINK>...</a>` - create a link, so that when you click on the link it will take you LINK
* `<br>` - insert a line break (new line)
* `<div>...</div>` - defines a section in the page
* `<ul><li>...</li><li>...</li></ul>` - makes a bulleted list

Lets use some on these in our file

```
<html>
  <head>
  	<title>Here is the title of the page</title>
  </head>
  <body>
     <h1>Welcome</h1>
     <p>Welcome to <b>our page</b>. Here we have an image from the internet of Tim Berners Lee, who invented HTTP and HTML <br><img src="http://webfoundation.org/docs/2009/10/berners-lee-570x366.jpg">
     
     <p>Here I can make my text <b><font color="green">green and bold</font></b> or <font color="red">red</font>. I can also link to <a href="http://www.google.com">Google</a><p>
  </body>
</html>
```

> Update the text for hello.html, save it and refresh the page. The page should look like
> If you click on the blue Google, it will open the page for http://www.google.com.
> 
>  ![](images/html1.png)
> 


Now we are going to make the server return a file.

> 1. Update hello.py and add the changes in <font color='red'>red</font> below
> 1. Save the file and restart the server
> 1. Open your browser to http://127.0.0.1:5000/. You should now see it says 'Hello, World! <font color=blue>Open file</font>'. Click on Open File.
> 1. Your browser should now you show you the same page as above and URL should now be http://127.0.0.1:5000/file .

<pre>
from flask import Flask<font color='red'><b>, render_template</b></font>
app = Flask(__name__)
    
@app.route('/')
def hello_world():
    return 'Hello, World! <font color='red'><b>&lt;a href="/file"&gt;Open file&lt;/a&gt;</b></font>'

<font color='red'><b>@app.route('/file')
def show_file():
   return render_template('hello.html')</b></font>
    
if __name__ == "__main__":
   app.run()
</pre>

### Return Codes
* 200
* 404

* Requets
* 

* `conda install -c conda-forge flask-admin`