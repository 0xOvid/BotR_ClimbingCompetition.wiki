For debugging purposes I will just walk through the setup script and explain what everything does

# Download one liner
First up is the download script

`wget -O - https://raw.githubusercontent.com/0xOvid/BotR_ClimbingCompetition/refs/heads/main/make.sh | sh`

this line simply gets the "make.sh" script from github and uses bash to execute it.


# Gloning the repo from GitHub
First in the script goes to github and downloads the whole repo and enters the resulting directory.

`git clone https://github.com/0xOvid/BotR_ClimbingCompetition`

`cd BotR_ClimbingCompetition/`


# Installing applications
Next it installs the required apps which in this case is just python3.12 venv (virtual environment), and then creates a venv for the project "botr"
`apt install python3.12-venv -y`
`python3 -m venv botr`

# Virtual environment and screen
Now it first enters a "screen" session and then starts the virtual environment

`screen -dm bash -c "`

`source botr/bin/activate`

# Install dependencies
Inside this virtual environment it then installs the python dependencies from the "requirements.txt" file
pip install -r requirements.txt

# Testing and running
Lastly the script runs tests on the app using pytest

`python -m pytest # for some reason tests fail on first run`

`python -m pytest`

Then removes the resulting files

`rm ./comp_exp.csv`

`rm ./record.log`

`rm ./tmptmpRoutes.csv`

`rm ./tmptmpUsers.csv`

And lastly runs the application in a while loop, meaning that its restarted every 10 seconds if the app crashes.

`while true; do flask run --host=0.0.0.0 -p 80; sleep 10; done"`