# Agenda
* Review of yesterday
  * Git
  * Sessions
* Game logic
* Python
* Writing the game
* Testing the game
* Creating the template
* Completing the game

## Setting Up

In atom, right click on `mysite` in the top left corner, choose "New File" and call it `start.bat`

Now open `start.bat` and enter the following text and then save it

```
set PYTHONPATH=.
set FLASK_APP=flask_app
set FLASK_DEBUG=1
```

Now when you want to set up the project

1. Open up "Anaconda Prompt"
2. Go to the project folder i.e `cd Desktop\camp\mysite`
3. **NEW** - run the start.bat file i.e. type `start.bat` and hit ENTER
4. Run flask i.e `flask run` and hit ENTER

### Game logic

1. Read in a list of words from a file (`words.txt`)
2. Randomly choose one of the words.
3. Let the user choose a letter. if it is -
   * already used - say "Repeat"
   * not legal - say "Error: not legal"
   * in the word, then update the guessed word to show the letters
   * not in the word - increase the number of errors
4. After we check
   * if there are no more letters to guess - WIN!
   * if there are 6 errors - LOOSE!


#### Implementation

Lets store the game state in a dictionary. We'll keep the following values

* `word` - the word that the user has to guess
* `errors`  - the number of errors, starts off at 0     
* `guessed` - a list of characters that the user guessed. It starts of as a list of underscore `_` characters. So if the word is 5 characters long, it would start off as `['_', '_', '_', '_', '_']`
* `chosen` - a list of the letters that the user has chosen. Starts off as `[]`

* function to read words.txt file and random choose a word
* we will define a dict that holds the game state and will store it in the `session` object.
* we will define a function call guess that takes a letter and game state, and returns the updated state

### Creating the game

1. Create 2 new files ( Right click `mysite` and choose `New File`) called

    * `game.py`
    * `words.txt`
1. Add to `words.txt` a few words, one per line and save the file, e.g. 

    ```
    computer
    house
    telephone
    carnival
    ```
    
#### The Game
Now we're going to edit `game.py`

1. Let's define the constants that we are going to use. Constants are variables that we do not expect to change. So we use UPPERCASE for their names. Paste the following into `game.py`

	```
	WORD_FILE = os.path.abspath(os.path.join(os.path.split(__file__)[0], "words.txt"))
	LETTERS = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
	           'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z']
	MAX_ERRORS = 6
	```
1. Lets now add a function to read in words and randomly choose a words.

	```
	import os
	import random
	
	WORD_FILE = os.path.abspath(os.path.join(os.path.split(__file__)[0], "words.txt"))
	LETTERS = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
	           'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z']
	MAX_ERRORS = 6
	
	def choose_word():
	    words = open(WORD_FILE).readlines()
	
	    # in case we have empty lines, we'll keep looping until
	    # we get a word that has some letters in it
	    word = ''
	    while len(word) == 0:
	        word = random.choice(words).strip().lower()
	    return word
	
	``` 