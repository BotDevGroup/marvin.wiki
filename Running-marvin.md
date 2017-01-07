# Getting started
***
Download the source with:

	$ git clone git@github.com:BotDevGroup/marvin.git

Install the bot with:

    (venv)$ python3 setup.py develop
    
Copy `default_settings.json` and rename it to `settings.json` (Open `settings.json` to customize it).
Remember to set your Telegram bot token on `telegram_token`.
This is also a good time to add any plugins.

    $ cp default_settings.json settings.json
    
    
# Running the bot:

* **Step One** - _Install `virtualenv`_:

Installation of `virtualenv`:

	$ sudo pip3 install virtualenv
	$ virtualenv --python=$(which python3) venv	# Use this command inside your project, once it's done you will see the virtualenv folder.

* **Step Two** - _Activate the `virtualenv`._:

Remember to run this inside the project:

	$ source venv/bin/activate

You should now see `(venv) user@host:~$`.

## Using Normal Run 

To start the bot

    (venv)$ ./marvind start
    
To stop the bot:

    (venv)$ ./marvind stop
    
To tail the logs:

    (venv)$ ./marvind bot_log
    
## Running in standalone mode [For Dev]

This mode is for dev purposes and for people running on Windows who don't have proper shell facilities.

To start the bot:

    (venv)$ python run_standalone.py
    
This will bring the bot up in the current shell, to exit just hit `Ctrl+C` and
confirm.

Running in this mode only requires MongoDB to be running.
    
## Shell

If you want a shell and a great debugger:
    
    $ ./marvind shell


####How to setup your Bot

1. Go ahead and talk to [@BotFather](https://telegram.me/BotFather) to generate your bot token key.
2. Now that you have your token already generated go to settings.json and add your token to `"telegram_token": "Your Token Goes Here"`
3. Go to the directory of the bot in your terminal and type `./marvind start`, once the bot has started, you'll see a message saying "OK". 
4. Now open Telegram, go to your bot and say '/hello' :)



***
# Installing plugins

Now that you have successfully completed the running steps, you can now continue installing plugins for marvin. ([Click Here](https://github.com/BotDevGroup/marvin/wiki/Plugins))  


Other references:
- [Telegram API documentation](https://core.telegram.org/bots/api)
- [python-telegram-bot documentation](https://pythonhosted.org/python-telegram-bot/)