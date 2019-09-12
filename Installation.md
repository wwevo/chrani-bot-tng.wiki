Create a python3.7 virtualenv and activate it

Clone the repository

Install required modules
> pip install -r requirements.txt

Populate the "bot/options" folder with config files. Without those files, default options will be used, expecting 7dtd default options as well.

bot/options/module_telnet.json (minimal)
`{`

    `"host": "127.0.0.1",`

    `"port": 26900,`

    `"password": ""`

`}`


bot/options/module_webserver.json
`{`

    `"host": "127.0.0.1",`

    `"port": 26905,`

    `"Flask_secret_key": "whateverisclever"`

`}`


run app.py

The bot should start up and start serving the webinterface.