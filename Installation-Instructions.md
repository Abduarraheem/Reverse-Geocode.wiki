# System Requirements and Dependencies
Our service is built in Python 3.8.5 using Flask. It was tested in both Windows and Linux environments. 
It uses virtual environments to separate dependencies and avert potential conflicts from the host's machine.
Our App was deployed and tested in Heroku, a cloud service providing Unix servers. 
The provided Makefile builds our app on linux machines. 

# Mapbox API 
Our Reverse Geocoding service is powered by Mapbox's Navigation API. To use our service, a Mapbox [Access Token](https://docs.mapbox.com/help/how-mapbox-works/access-tokens/) is required. Obtain your access token by creating an [account](https://account.mapbox.com) and [visiting this URL](https://account.mapbox.com/access-tokens/)

Terms and Conditions: Mapbox bases the [pricing of their Navigation API](https://www.mapbox.com/pricing/#matching) on number of calls per month, the first 100,000 are free. 

# Configuration
We have created two methods of configuring your build with a Mapbox Access token:
### 1. Locally with a config.ini: 
* edit `config_template.ini` and paste in your Token.
* rename this to `config.ini`
* This works well for local testing and debugging from your own machine.

### 2. Using the environment variables of a remote server
* If you don't want to put your Access token in a file, you can set your remote server's Environment Variables or Config Vars to include your Mapbox Access Token, our app checks environment variables if it cannot find a `config.ini`

# Installation Process
We have provided a Makefile with several functions: 

`env: Builds a virtual environment in the current directory` 

`run: activates the virtual environment and starts the web sever using Green Unicorn`

`clean: removes the app and virtual environment using rm -rf`


To Install, run `make env`, then `make run`
