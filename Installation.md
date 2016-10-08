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


***
# Running marvin

Now that you have completed the installation steps, you can now continue with running marvin. ([Click Here](https://github.com/BotDevGroup/marvin/wiki/Running-marvin))