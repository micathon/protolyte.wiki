## Introduction

[Picrotapes](http://picrotapes.com) is an open source (completely free) web-based image sharing tool written in Python, which makes use of Flask and Dropbox. Every image is stored in either an image folder (called a row, which may contain multiple images) or a folder named "$" contained in an image folder. All rows are stored in tapes. The Picrotapes database contains a list of tapes.

Images are displayed in either a grid (defaults to 3 rows by 6 columns) or a single large image. The image grids corresponding to the tapes in the database are called grid outers. The grids corresponding to rows are called grid inners. The grids corresponding to "$" subfolders of rows are called grid cores. Row names beginning with an underscore are ignored. The user's local Dropbox folder is an ancestor folder of the root folder of all rows. To launch Picrotapes, visit localhost:5000 in your browser.

## Commands

* Right Arrow: next image/grid
* Left Arrow: previous image/grid
* Up Arrow: single > grid inner > grid core > grid outer > cycle thru tape list
* Down Arrow: single outer > grid core > grid inner (grid outer: no action)
* Click: folder name > grid > single > toggle folder name display (lower right corner)
* Esc: toggle display of tape name and list of row names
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
* H, ?: cycle > help screen > no help displayed > column(s) of command letter buttons