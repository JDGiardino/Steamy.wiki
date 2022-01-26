This walkthrough is for setting up the Steamy bot on your Discord server

### Step 1) Install Git

You'll need to install git to preform git commands in the terminal and thus clone (and future update) this repository.  You can install it [here](https://gitforwindows.org/) and follow the installation keeping everything default. 

### Step 2) Install Python

Next you'll need the latest version of Python from [here](https://www.python.org/downloads/windows/).  Make sure you check off `Add Python to PATH` at the bottom of the installer before proceeding :

![python_installer](https://user-images.githubusercontent.com/14614633/150685352-98169df6-29cf-40cc-90b7-b27d0b9ef3b6.png)

If at the end of the installation you see a `Disable path length limit`, you need click this! Otherwise `python` might not be set as an enviornment variable:

![unnamed (5)](https://user-images.githubusercontent.com/14614633/150688245-03c1f538-7e44-4c13-b5bf-ec8decde7b4b.png)


After installed type `python` in the command prompt to confirm proper setup.  It should show your current Python version:
![python_commandline](https://user-images.githubusercontent.com/14614633/150685563-a606ea25-f408-43a9-b67a-52a3cc566060.png)


*Note : If you have Microsoft Store version of Python installed this may cause issues running Poetry later on*

### Step 3) Install Poetry

Now you'll need to install Poetry which is a dependency management and packaging tool for Python.  Poetry will be how you actually run the code for the Steamy bot.  There's documentation you could follow [here](https://python-poetry.org/docs/), or you can simply : 
* Download the script from [here](https://install.python-poetry.org) 
* Open the command prompt and change directories via `cd` to where the script was installed (usually `cd desktop`)
* Execute the file with `python install-poetry.py` ![install-poetry](https://user-images.githubusercontent.com/14614633/150686354-9391fd26-57ba-428c-aaaf-4af137a75818.png)
* As the installation print out on the terminal states, you'll need to add the Poetry directory as an environment variable in your PATH.  Go to `View advanced system settings` > `Environment Variables...` and find `Path` under `System variables`.  Edit `Path` > Click `New` > and paste the Poetry bin directory specified in the installation print out on your terminal:  ![poetry_to_PATH](https://user-images.githubusercontent.com/14614633/150686925-69936ee6-7fca-42fa-9b93-9427a208609b.jpg)

You can confirm success of these steps by **opening a new terminal** and typing `poetry --version`, which should show your Poetry version without any errors.  

### Step 4) Setup Repository

Now you're ready to clone the repository.  Type `git clone https://github.com/JDGiardino/Steamy.git` into the command prompt and you should see :

<img width="780" alt="Screen Shot 2021-12-30 at 12 25 46 PM" src="https://user-images.githubusercontent.com/14614633/147774473-667cc8dc-ac85-4b60-a6cf-c8bfdeb5d5e5.png">

Then just change directories to Steamy folder `cd steamy` and type `poetry update` to install the project dependencies in this Poetry enviornment.  

### Step 5) Setup Steam API Key

In order to run this bot, you'll need to setup a personal Steam API key from https://steamcommunity.com/dev/apikey.  This is a sensitive secret key you should not share with anyone!  Once you've copied the key you'll want to create a new environment variable to assign it to, similar to editing the `Path` environment variable in step 3.  This newly created environment variable needs to be named `STEAM_API_KEY` and the value should be your Steam API key you copied. 

### Step 6) Setup Discord Bot Token

Now you'll actually set up the bot user. Head to https://discordapp.com/developers and login. From there create a new application, set the name to `Steamy` and image to [the Steam icon](https://www.google.com/search?q=steam+icon&tbm=isch&source=iu&ictx=1&vet=1&fir=8hynYjVJFUF0dM%252CGb1T95sztjRmTM%252C_%253BAchSpA4DjH7QEM%252CnpkQdL8RtTSFyM%252C_%253B-zUyjeBm6ovCVM%252CXN0pmEHbiKS9OM%252C_%253B9hMXImxvW8jXlM%252CcONmuWK17pebeM%252C_%253B_kZqmSftoyURFM%252Ct6coTpJ2-ez1cM%252C_%253B_cU8gNUrJjwzUM%252CS4yjjc59yanu1M%252C_%253B2bCRaHhwcPxBVM%252CXN0pmEHbiKS9OM%252C_%253BNELS2oRXrI_PQM%252C7vZQI2uA8MoknM%252C_%253BEw3iklGCEwGyHM%252Cei_evZrmv3uADM%252C_%253BqOFth9jwk4ePEM%252Cyr-RlZ0T72YoXM%252C_%253BT-9GmSS8r4yDRM%252CtsFgddCOw6LEmM%252C_%253BSQPlt-acUToaEM%252CZWxpyNNPMivswM%252C_%253BH_Ou-2mQVJaNDM%252CXN0pmEHbiKS9OM%252C_%253B5iyGTYYk4B8HWM%252CG6XDcJvebhgsEM%252C_%253BiqIG3IrK38jYfM%252C1PK0z6m7vot2DM%252C_&usg=AI4_-kTteM0yhUUXpC9Li1GpkFvWedHycg&sa=X&ved=2ahUKEwj18PGvtMj1AhXhg-AKHXo5C8QQ9QF6BAgHEAE#imgrc=8hynYjVJFUF0dM), and then click the `Bot` tab on the left. Click `Add bot user` and once that's created, copy the token.  Similar to Step 5, create a new environment variable named 'DISCORD_BOT_TOKEN` and the value should be the token you copied. 

### Step 7) Add Bot to your Discord Server

With everything setup you'll now want to invite the bot user to your Discord server.  You can invite it to your server by going to the `OAuth2` tab on the bots application page you set up previously. Once you're there, under scopes check the box that says `bot`, and copy/paste the link it generates into your browser.  There is also [Discord documentation here](https://discordpy.readthedocs.io/en/stable/discord.html) that walks through this part.


### Step 8) Running the Bot
You are all setup and finally ready to run the Steamy bot!  

Simply open command prompt, `cd steamy` and `start /b poetry run start-steamy`.  This runs Steamy in the background, so long as you keep the command prompt open the Steamy bot will be online.  Likewise, closing the command prompt ends Steamy.  If you restart your computer you'll just need to enter the command again.