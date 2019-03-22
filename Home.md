## Introduction

This Picrolyte project is the prototype of a more ambitious project (the full version) which attempts to monetize Picrolyte functionality. The full version is no longer under development. To launch Protolyte, visit localhost:6996 in your browser after running its Python script.

## Image Database Structure

Every image is stored in either an image folder (called a picro, which may contain multiple images) or a folder named "$" contained in an image folder. All picros (rows of pictures) are stored in bytros. The Picrolyte database consists of a list of bytros. Only one bytro is stored in RAM at any given time

Images are displayed in either a grid of 3 rows by 6 columns, or a single large image. The image grids corresponding to picros are called grid inners. The grids corresponding to "$" subfolders of picros are called grid cores. The grids corresponding to the bytros in the database are called grid outers.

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
* Click: grid > paste if clipboard has image file, current image file is moved to hole or end
* Click: caption > edit caption
* H, ?: cycle > help screen > no help displayed > column(s) of command letter buttons
