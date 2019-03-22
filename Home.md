## Introduction

This [Picrolyte](http://treenimation.net/picrolyte/) project is the prototype of a more ambitious project (the full version) which attempts to monetize Picrolyte functionality. The full version is no longer under development. To launch Picrolyte, visit localhost:6996 in your browser after running its Python script.

## Image Database Structure

Every image is stored in either an image folder (called a picro, which may contain multiple images) or a folder named "$" contained in an image folder. All picros (rows of pictures) are stored in bytros. The Picrolyte database consists of a list of bytros. Only one bytro is stored in RAM at any given time

Images are displayed in either a grid of 3 rows by 6 columns, or a single large image. The image grids corresponding to picros are called grid inners. The grids corresponding to "$" subfolders of picros are called grid cores. The grids corresponding to the bytros in the database are called grid outers.

## Commands

* Right Arrow: next image/grid/picro
* Left Arrow: previous image/grid/picro
* Click: picro name > grid innner > single
* Click: grid core > single
* Click: grid outer > single outer
* Up Arrow: single > grid inner > grid core > grid outer > cycle thru bytro list
* Down Arrow: single outer > grid outer > grid core > grid inner
* Enter: toggle display of bytro name, list of picro names / grid or single
* R: reshuffle image lists
* Z: initialize current list indexes to zero
* S, T: sync database/bytro with image file hierarchy
* H: toggle help menu
* Load Picrolyte: initialize and reshuffle picros
