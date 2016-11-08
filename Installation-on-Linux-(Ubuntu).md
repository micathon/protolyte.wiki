1. $ sudo apt-get install python-virtualenv
1. $ mkdir facelooks
1. $ cd facelooks
1. $ virtualenv venv
1. $ . venv/bin/activate
1. _now venv has been activated_
1. $ deactivate
1. $ pip install Flask
1. _assume current user is "mike"_
1. _edit .bashrc_
1. export FACES_PATH="/home/mike/facelooks/faces"
1. export FLASK_APP="faces.py"
1. _save .bashrc_
1. restart Terminal
1. 
