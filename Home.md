## Introduction

[Randeepic](http://randeepic.com) is an open source (completely free) web-based image sharing tool written in Python, which makes use of Flask and Dropbox.

Every image is stored in either an image folder or a folder named "$" contained in an image folder. All image folders are stored in superfolders. A special superfolder named "z" contains the primary image folders. A subfolder of "z" which is also named "z" contains the tertiary image folders. All other image folders are designated as secondary image folders. Images are displayed in either a grid (defaults to 3 rows by 6 columns) or a single large image. The primary, secondary, and tertiary grids are collectively called grid outers. The grids beneath image folders are collectively called grid inners. The grids beneath "$" folders are collectively called grid cores. Image folder names beginning with an underscore are ignored. The user's local Dropbox folder is an ancestor folder of the root folder of all image folders.

## Commands

* Right Arrow: next image/grid
* Left Arrow: previous image/grid
* Up Arrow: single > grid inner > grid core > grid outer > cycle: primary/secondary/tertiary
* Down Arrow: single outer > grid core > grid inner (grid outer: no action)
* Click: folder name > grid > single > toggle folder name display (lower right corner)
* Esc: toggle display of superfolder name and list of image folder names
* R: reshuffle image lists
* Z: initialize current list indexes to zero
* S: sync database with image file hierarchy
* D: single > delete image file
* X, C: single > cut/copy image file
* U: undo cut/copy/delete/paste
* Click: grid > paste if clipboard has image file, current image file is moved to hole or end
* Click: caption > edit caption
* K: toggle display of kaptions
* M: toggle max mode, maximize size of single image
* F: find users (perform search)
* H, ?: cycle > help screen > column(s) of command letter buttons > no help displayed
