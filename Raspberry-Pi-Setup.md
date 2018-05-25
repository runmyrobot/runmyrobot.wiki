# Getting your raspberry pi running with letsrsudo python -m pip install -r requirements.txt
obot!
## Install requirements
* `sudo apt-get update`
* `sudo apt-get install ffmpeg python-serial python-dev libgnutls28-dev espeak python-smbus python-pip git alsa-lib`
* `git clone https://github.com/runmyrobot/runmyrobot`
* `cd runmyrobot`
* `sudo python -m pip install -r requirements.txt`
## Setting up your start_robot file
* While in the runmyrobot directory run this command to copy your start_robot file outside of the runmyrobot folder `cp scripts/start_robot /home/pi`
* To edit your start_robot file to add in appropriate arguments run the command `nano /home/pi/start_robot` then edit accordingly.
* Once you have your start_robot file filled in appropriately to have it run on startup run the following command `sudo crontab -e` and insert the following text `@reboot /bin/bash /home/pi/start_robot`