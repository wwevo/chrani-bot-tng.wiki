# This is my general installation routine.
I am using tmux and separate users for the bot and server, your approach may vary ^^  
I have a user 7dtd-chrani-bot and a user sdtd_a18, both reside in their homes in /opt

## Start the session
`tmux new-session -s pve-vp`

	| if it already exists  
	'--> `tmux attach-session -t pve-vp`

## Clone the git repository
	`git clone https://github.com/wwevo/chrani-bot-tng.git`  
	`cd chrani-bot-tng`  
	`git pull origin testing`  

## Create a python3.7 virtualenv and activate it
	`cd ..` (if still in the bot directory)

>	 To get Python3.7 for my ubuntu 16.04 LTS (it might be available on your system. check with python -V)  
> 		sudo apt-get update  
> 		sudo apt-get install software-properties-common  
> 		sudo add-apt-repository ppa:deadsnakes/ppa  
> 		sudo apt-get update  
> 		sudo apt-get install python3.7  

	`python3.7 -m venv venv`  
	`source venv/bin/activate`
	

## Install required python modules
	`pip install --upgrade pip`  
	`pip install -r chrani-bot-tng/requirements.txt`

## Populate the "bot/options" folder
Without those files, default options will be used, expecting 7dtd default options as well.

	chrani-bot-tng/bot/options/module_telnet.json (minimal):
		{ "host": "127.0.0.1", "port": 26900, "password": "" }

	chrani-bot-tng/bot/options/module_webserver.json (minimal):
		{"host": "127.0.0.1", "port": 26905, "Flask_secret_key": "whateverisclever" }

## run app.py

	`python3.7 /opt/7dtd-chrani-bot/pve-vp/chrani-bot-tng/app.py`

