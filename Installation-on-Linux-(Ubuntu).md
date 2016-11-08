1. $ sudo apt-get install python-virtualenv
1. $ mkdir facelooks
1. $ cd facelooks
1. $ virtualenv venv
1. $ . venv/bin/activate
1. **Now venv has been activated**
1. $ deactivate
1. $ pip install Flask
1. _assume current user is "mike"_
1. _edit .bashrc_
1. export FACES_PATH="/home/mike/facelooks/faces"
1. export FLASK_APP="faces.py"
1. _save .bashrc_
1. restart Terminal
1. $ cd facelooks
1. _next (optional) command initializes empty database:_
1. $ flask initdb
1. $ cd faces
1. $ python faces.py
1. _go on the Internet_
1. _type one of the following 2 addresses in the address bar:_
1. localhost:6996/foldr
1. 127.0.0.1:6996/foldr
1. _open Terminal to display debug/progress info_
1. press Ctrl+C to terminate the Flask web server


