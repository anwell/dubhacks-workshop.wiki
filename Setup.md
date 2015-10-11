1. Install a text editor like [Atom](https://atom.io/) or [Sublime Text](http://www.sublimetext.com/3)
2. Create a folder called `dubhacksworkshop` on your computer.
3. Download [ngrok](https://ngrok.com/), unzip it, and put the `ngrok.exe` or `ngrok` file into the `dubhacksworkshop` folder you created
4. Install [Python 2.7.10](https://www.python.org/downloads/)

    1. If you're on Windows, make sure you set "Add python.exe to PATH" to "Will be installed on local hard drive"

    ![Python](http://cdn5.howtogeek.com/wp-content/uploads/2014/10/Python-8.jpg)
5. Open the application "Terminal" on Mac or "Command Prompt" on Windows
6. Type in `cd ` (note the space at the end)
7. Drag the `dubhacksworkshop` folder onto the Terminal application. The application should look like this:
    ![terminal](http://i.imgur.com/okUeE7d.png)
8. Press enter
9. Type in the following command and press enter
    1. If on Windows: `pip install flask unirest`
    2. If on Mac/Linux: `sudo pip install flask unirest`
10. Sign up for an account at Mashape: https://www.mashape.com/signup
11. You're now ready to start the workshop!

## At the workshop
Begin by copying and pasting the following code into your `dubhacksworkshop` folder and name it `app.py`
```
from flask import Flask
from flask import render_template
from flask import request
import unirest

app = Flask(__name__)
#Put code below here



# Put code above here
if __name__ == '__main__':
	app.run(debug=True)
```

https://market.mashape.com/ismaelc/yoda-speak


```
from flask import Flask
from flask import render_template
from flask import request
import unirest

app = Flask(__name__)
#Put code below here

@app.route('/')
def home():
    return render_template('home.html')

@app.route('/yoda')
def yoda():
    # These code snippets use an open-source library. http://unirest.io/python
    sentence = "Welcome. I am making a website."
    response = unirest.get(
        "https://yoda.p.mashape.com/yoda?sentence=" + sentence,
          headers={
            "X-Mashape-Key": "UrPgYMW7BqmshJbERNUbFsZE6h1vp14wFsTjsnPDu8bD5UTaf0",
            "Accept": "text/plain"
          }
        )
    return response.body

@app.route('/about')
def about():
    return 'This is the about page'

# Put code above here
if __name__ == '__main__':
    app.run(debug=True)


# 1. Create templates folder
# 2. Create templates/home.html file
# 3. Change line 11 to ... render_template('home.html')
```