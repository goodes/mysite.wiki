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