Welcome to the TechnicAntani wiki!
# TechnicAntani
This is a rewrite of TechnicSolder in python-django 1.7. It has a couple of requirements:
 * python >= 3
 * I recommend running this on Linux or OSX. Though I've coded careful enough to possibly have it running on windows
 I cannot assure it runs 100% smooth there. So you're on your own. Ah, I also happen to drop in /dev/null issues with
 windows OS unless it's a pull request.  

## Usage
Some example repos are [here](https://github.com/mosconidebugging)

## Why
TechnicSolder is a good thing. Unfortunately it's written in PHP and is not meant for geeks.
TechnicAntani adds some features that I missed when running Solder on my mc server. Here are some:
 * database-less mod and modpack repo. It means you can copy a modrepo and pack from somebody and start hacking on your own modpack instantly.
 * adding new mods is not easy. But there are ways to automate it. "import json" 
 * caching mechanism for mods/files
 * Technic Platform integration. Implements solder api
 * Other solder features