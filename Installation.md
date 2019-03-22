### Installation on Ubuntu Linux/Windows
Note: this wiki page is obsolete, faces/facelooks substrings no longer valid

1. $ mkdir picro
1. $ cd picro
1. Linux> $ python3 -m venv venv
1. Windows> $ py -3 -m venv venv
1. Linux> $ . venv/bin/activate
1. Windows> $ venv\Scripts\activate
1. **Now venv has been activated**
1. $ pip install Flask
1. **Assume current user is "mike" and root folder of his projects is Documents**
1. **Edit .bashrc**
1. export PICRO_PATH="/home/mike/Documents/picro"
1. export FLASK_APP="picro.py"
1. **Save .bashrc**
1. **Restart Terminal**
1. $ cd facelooks
1. **Next (optional) command initializes empty database:**
1. $ flask initdb
1. $ cd faces
1. $ python faces.py
1. **Go on the Internet**
1. **Type one of the following 2 addresses in the address bar:**
1. localhost:6996/foldr
1. 127.0.0.1:6996/foldr
1. **Open Terminal to display debug/progress info**
1. **Press Ctrl+C to terminate the Flask web server**


