# Getting started
***
* **Step One** - _Activate the `virtualenv`_:
If you are not already within the virtual environment, run:

```bash
    $ source venv/bin/activate
```
You should now see (venv) user@host:~$. This means you are within the virtual environment.
For reference, all commands that start with (venv) require you to be within the virtual environment.

* **Step Two** - _Run marvin_:

## Standalone (Recommended for development)

```bash
    (venv)$ ./run_standalone.py
```
Stop the bot with `Ctrl+C` then answer `y` and hit `Enter` when prompted to quit.
Running in this mode only requires MongoDB to be running.

## Daemon

To start the bot

    (venv)$ ./marvind start
    
To stop the bot:

    (venv)$ ./marvind stop
    
To tail the logs:

    (venv)$ ./marvind bot_log
   
## Shell

If you want a shell and a great debugger:
    
    $ ./marvind shell


***
# Installing plugins

Now that you have successfully completed the running steps, you can now continue installing plugins for marvin. ([Click Here](https://github.com/BotDevGroup/marvin/wiki/Plugins))  


Other references:
- [Telegram API documentation](https://core.telegram.org/bots/api)
- [python-telegram-bot documentation](https://pythonhosted.org/python-telegram-bot/)