# Requirements

- [Python 3.5](https://www.python.org/downloads/release/python-352/)
- [MongoDB](https://www.mongodb.com/download-center#community)

## Optional Requirements
- Memcached ([Windows](https://commaster.net/content/installing-memcached-windows)/[Ubuntu](https://memcached.org/downloads)/Mac: `$ brew install memcached`)

Memcached is needed if you want real caching, remember to install a python driver (pylibmc or python-memcached) and adjust your settings accordingly. 


# OS Installation Guide

###Linux 

* **Step One** _- Install `python3.5`, `memcached`, `pip3` and others._:

#####Ubuntu 
(Tested in Ubuntu 16.04)

	# apt-get update
	# apt-get install git python3.5 python3-all-dev python3-pylibmc python3-pip python3-dogpile.cache python3-dateutil python3-sqlalchemy python3-blinker memcached
	# apt-get install -y libmemcached-dev zlib1g-dev libssl-dev python-dev build-essential

#####Arch Linux
	# pacman -S memcached mongodb libmemcached boost

# Get the code

* **Step Two** - _Clone marvin's repository_:

```bash
    $ git clone git@github.com:BotDevGroup/marvin.git
    $ cd ./marvin
```

* **Step Three** - _Create and customize your settings.json file_:

Copy `default_settings.json` and rename it to `settings.json` then open it with your favorite editor to customize it.
*Remember* to set your Telegram bot token on `telegram_token`. Talk to ([@BotFather](https://telegram.me/BotFather)) if you still don't have one.

```bash
    $ cp default_settings.json settings.json
    $ vi settings.json # Or your favorite editor
```

# Set-up your Python environment

* **Step Four** - _Install `virtualenv`_:

```bash
    # pip3 install virtualenv
    $ virtualenv --python=$(which python3) venv
```

You should now see a `venv` folder, you can verify this with:

```bash
    $ ls 
```

* **Step Five** - _Activate the `virtualenv`._:

```bash
    $ source venv/bin/activate
```

You should now see `(venv) user@host:~$`. This means you are within the virtual environment.

* **Step Six** - _Install the bot and its dependencies`_:

Remember that you should run this command only if you are within the virtual environment.

```bash
    (venv)$ python3 setup.py develop
```

***
# Running marvin

Now that you have completed the installation steps, you can now continue with running marvin. ([Click Here](https://github.com/BotDevGroup/marvin/wiki/Running-marvin))