## Introduction

[Flakshare](http://flakshare.com) is an open source (completely free) web-based image sharing tool written in Python, which makes use of Flask and Dropbox.

Every image is stored in either an image folder or a folder named "$" contained in an image folder. All image folders (with certain exceptions) are stored in superfolders. A special superfolder named "z" contains the primary image folders. A subfolder of "z" which is also named "z" contains the tertiary image folders. All other image folders are assumed to be secondary image folders. Images are displayed in either a grid (defaults to 3 rows by 6 columns) or a single large image. The primary, secondary, and tertiary grids are collectively called grid outers. The grids beneath image folders are collectively called grid inners. The grids beneath "$" folders are collectively called grid cores. Image folder names beginning with an underscore are ignored. The user's local Dropbox folder is an ancestor folder of the root folder of all image folders.

## Commands

1. Right Arrow: next image/grid
1. Left Arrow: previous image/grid
1. Up Arrow: single > grid inner > grid core > grid outer > cycle: primary/secondary/tertiary
1. Down Arrow: single outer > grid core > grid inner (grid outer: no action)
1. Click: grid > single
1. R: reshuffle image lists
1. Z: initialize current list indexes to zero
1. S: sync database with image file hierarchy
1. F: find users (perform search)
1. Load Flakshare: initialize and reshuffle image lists

