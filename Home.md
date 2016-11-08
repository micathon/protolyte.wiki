## Introduction

[Facelooks](http://facelooks.org) lets you manage your image collection, is written in Python, and requires a free tool called [Flask](https://github.com/pallets/flask) (its database is SQLite which is bundled with Python). Facelooks is open source and web-based, yet almost all images are stored on the local hard drive. Facelooks' basic features let you navigate a tree of folders and image files using the arrow keys. Bottom-level folders let you display images in a grid. Clicking on the grid expands the image to full-screen.

## Advanced Features

1. Play videos
1. Combine up to 3 images on one slide
1. Modify image ordering in grid
1. Access bookmark list
1. Tag images
1. Magnify images (zoom in)
1. Use URL builder to access web addresses which contain facelooker name
1. Use URL builder to step through a numbered list of images

## Basic Features

1. Folder List

        Left/Right: select  
        Up: parent folder list  
        Down/Enter: grid  
        Click: grid  

1. Grid of Images

        Left/Right: previous/next grid  
        Up: folder list  
        Down/Enter: mono (current image)  
        Click: mono  

1. Mono Image

        Single image  
        Left/Right: previous/next image  
        Up: grid  
        Click: grid + current image  

## Slide-Handler

Up to 3 images displayed side-by-side. Clicking on any of the 3 images removes it. Clicking on white space toggles the display of a gray rectangle. Whenever a gray rectangle has been activated (displayed), and then an image other than the current slide is displayed and clicked on, the current slide is displayed and the image clicked on replaces the gray rectangle.


