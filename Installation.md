### Installation on Ubuntu Linux/Windows

1. **Run your terminal (command prompt)**
1. **Install Python 3 if needed**
1. **If Python 3 not installed, entering python3 gives an error message**
1. **For project root, use picro, not picrolyte**
1. $ mkdir picro
1. $ cd picro
1. Linux> $ python3 -m venv venv
1. Windows> $ py -3 -m venv venv
1. Linux> $ . venv/bin/activate
1. Windows> $ venv\Scripts\activate
1. **Now venv (virtual-environment) has been activated**
1. $ pip install Flask
1. **Assume current user is "mike" and root folder of his projects is Documents**
1. **Under Windows the following Edit/export commands are replaced with their equivalents**
1. **Edit .bashrc**
1. export PICRO_PATH="/home/mike/Documents/picro"
1. export FLASK_APP="picro.py"
1. **Save .bashrc**
1. **Restart Terminal**
1. $ cd picro
1. **All bytro folders located in picro/static/pixroot/**
1. **All image folders one level below (in the bytro folders)**
1. **After setting up your initial bytros, image folders/files, continue:**
1. **Next command initializes internal database:**
1. $ flask initdb
1. $ python3 picro.py
1. **Run your web browser**
1. **Type one of the following 2 addresses in the address bar:**
1. localhost:6996/load
1. 127.0.0.1:6996/load
1. **Open Terminal to display debug/progress info**
1. **Terminal will display yes/no prompt: enter Y**
1. Browser will display "Run picro" in empty client window when done
1. **Press Ctrl+C to terminate the Flask web server**
1. **To launch Picrolyte:**
1. $ cd picro
1. Linux> $ . venv/bin/activate
1. Windows> $ venv\Scripts\activate
1. $ python3 picro.py
1. **Run your web browser**
1. **Type one of the following 2 addresses in the address bar:**
1. localhost:6996
1. 127.0.0.1:6996
1. **Press Ctrl+C again to terminate the Flask web server**
