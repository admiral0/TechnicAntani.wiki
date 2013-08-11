## Gnu/Linux (Should be the same for Mac OSX)
Code is designed to run under GNU/Linux, but should be able to run on any OS that python and django run on.

### Requirements
You should install these using your package manager
* Python >= 2.6
* django = 1.5
* pil aka python-imaging

### Getting your hands dirty
1. Get to a directory of choice  
`git clone http://github.com/AntaniCraft/TechnicAntani.git`  
2. Enter the directory
`cd TechnicAntani`
3. Edit TechnicAntani/settings.py with settings [for your environment](https://github.com/AntaniCraft/TechnicAntani/wiki/Editing-Settings#development)
4. Create database/tables and admin user
`./manage.py syncdb`  

### Running development server
Enter TechnicAntani directory  
`./manage.py runserver`  
That's it. You should have now running the server on http://127.0.0.1:8000/
