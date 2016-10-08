# Requirements

- [Python 3.5](https://www.python.org/downloads/release/python-352/)
- [MongoDB](https://www.mongodb.com/download-center#community)

## Optional Requirements:
- [RabbitMQ](https://www.rabbitmq.com/download.html)
- Memcached([Windows](https://commaster.net/content/installing-memcached-windows)/[Ubuntu](https://memcached.org/downloads)/Mac: `$ brew install memcached`) 

You'll need RabbitMQ if you want to run the bot with Celery support

Memcached is needed if you want real caching, remember to install a python driver (pylibmc or python-memcached) and adjust your settings accordingly. 


# OS Installation Guide

###Linux 
This article assumes that you have user with `sudo` privileges. (DON'T USE ROOT FOR DEVELOPMENT)


***
* **Step One** _- Install `python3.5`, `rabbitmq`, `memcached`, `pip3` and others._:

#####Ubuntu 
(Tested in Ubuntu 16.04)

	$ sudo apt-get update
	$ sudo apt-get install git python3.5 python3-all-dev python3-pylibmc python3-pip python3-celery python3-dogpile.cache python3-dateutil python3-sqlalchemy python3-blinker rabbitmq-server memcached 
	$ sudo apt-get install -y libmemcached-dev zlib1g-dev libssl-dev python-dev build-essential

#####Arch Linux
	$ sudo pacman -S memcached rabbitmq mongodb libmemcached boost


* **Step Two** - _Install `celery` and `mongoengine`_:

Check for celery if is the requirement version:

	$ pip3 install --upgrade "celery==3.1.23"
	$ pip3 install mongoengine

* **Step Three** - _Install `virtualenv`_:

Installation of `virtualenv`:

	$ sudo pip3 install virtualenv
	$ virtualenv --python=$(which python3) venv	# Where venv will be the virtualenv folder.

* **Step Four** - _Activate the `virtualenv`._:

Remember to run this inside the project:

	$ source venv/bin/activate

You should now see `(venv) user@host:~$`.


# Getting started
***
Download the source with:

	$ git clone git@github.com:BotDevGroup/marvin.git

Install the bot with:

    (venv)$ python3 setup.py develop
    
Copy `default_settings.json` and rename it to `settings.json` (Open `settings.json` to customize it).
Remember to set your Telegram bot token on `telegram_token`, as well as the urls for memcached/rabbitmq.
This is also a good time to add any plugins.

    $ cp default_settings.json settings.json
    
    
# Running the bot:

## Using Celery 

To start the bot with celery (allows for asynchronous tasks, and scheduled tasks):

    (venv)$ ./marvind start
    
To stop the bot:

    (venv)$ ./marvind stop
    
To tail the logs:

    (venv)$ ./marvind celery_log
    
## Running in standalone mode

This mode is for dev purposes and for people running on Windows who can't or
aren't willing to run Celery.

To start the bot:

    (venv)$ python run_standalone.py
    
This will bring the bot up in the current shell, to exit just hit `Ctrl+C` and
confirm.

Running in this mode only requires MongoDB to be running.
    
## Shell

If you want a shell and a great debugger:
    
    $ pip install ipython ipdb
    $ ./marvind shell


####How to setup your Bot

1. Go ahead and talk to [@BotFather](https://telegram.me/BotFather) to generate your bot token key.
2. Now that you have your token already generated go to settings.json and add your token to `"telegram_token": "Your Token Goes Here"`
3. Make sure you have rabbitmq and memcached installed in your system. 
4. Go to the directory of the bot in your terminal and type `./marvind start`, once the bot has started, you'll see a message saying "OK". 
5. Now open Telegram, go to your bot and say '/hello' :)



Other references:
- [Telegram API documentation](https://core.telegram.org/bots/api)
- [python-telegram-bot documentation](https://pythonhosted.org/python-telegram-bot/)