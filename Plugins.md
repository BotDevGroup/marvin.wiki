#Getting Started
Download the source:

    $ git clone git@github.com:BotDevGroup/marvinbot_sample_plugin.git

Install the plugin into your virtualenv:

    (venv)$ python setup.py develop

Open your marvinbot `settings.json` and `marvinbot_sample_plugin` to your
`plugins` list.

Optionally, append some configuration:

    "marvinbot_sample_plugin": {
        "init_message": "O HAI"
    }

Restart your marvinbot and talk to your bot :)

#Creating your own Plugin
Create your own setup.py and edit your info.
![setup.py](http://i.imgur.com/574P7Ul.png)