
# Overview
This page details the installation process for our Reverse Geocoding service 

# System Requirements and Dependencies
Our service is built in Python 3.8.5 using Flask. It was tested in both Windows and Linux environments. 
It uses virtual environments to separate dependencies and avert potential conflicts from the host's machine.
Our App was deployed and tested in Heroku, a cloud service providing Unix servers. 


# Mapbox API 
Our Reverse Geocoding service is powered by Mapbox's Navigation API. To use our service, a Mapbox [Access Token](https://docs.mapbox.com/help/how-mapbox-works/access-tokens/) is required. Obtain your access token by creating an [account](https://account.mapbox.com) and [visitng this URL](https://account.mapbox.com/access-tokens/)

Once you have your Access Token, place it in the config.py file to allow our service to use it. 

Terms and Conditions: Mapbox bases the [pricing of their Navigation API](https://www.mapbox.com/pricing/#matching) on number of calls per month, the first 100,000 are free. 

# Installation Process
We have provided a Makefile with several functions: 

`env: Builds a virtual environment in the current directory`

`run: activates the virtual environment and starts the web sever using Green Unicorn`

`clean: removes the app and virtual environment using rm -rf`

which will create a virtual environment and install the needed python dependencies 
run this make file using "make"
The run.sh file will launch the flask app. 
