#Getting Started
####Download the desired plugin ([Plugin list](https://github.com/BotDevGroup/marvin/wiki/Plugin-List/))  
Example:

    $ git clone git@github.com:BotDevGroup/marvinbot_sample_plugin.git

####Install the plugin into your virtualenv _(virualenv is supposed to be installed in your marvin folder)_:

    (venv)$ python3 setup.py develop

Open your marvin and edit `settings.json` and add `marvinbot_sample_plugin` to your plugins list.  


Optionally, append some configuration:

    "marvinbot_sample_plugin": {
        "init_message": "O HAI"
    }

Restart your marvinbot and talk to your bot :)

#Creating your own Plugin
Create your own setup.py and edit your info.  
![setup.py](http://i.imgur.com/574P7Ul.png)