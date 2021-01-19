# Pharo 9 Installation hints
Pharo 9 is in flux, and installation requirements change. This page will try to keep up with what is working.

## All platforms
### Using the launcher
* Get new images with the `New` button in the upper left of the launcher
  * In the Image creation window, clicking on `Pharo 9.0 (development version)` will, if you're lucky, get you a long list of builds from which to choose. If you're less lucky, after a while you'll get an error dialog that asks if you want to retry. Drag the progress bar off of the top of the dialog so you can press the `Retry` button. Two tries is typically enough to succeed. It may depend on the load on the files.pharo.org server.
  * In the resulting list, choose the build you want and press `Create image`.
    * See this wiki's home page for a likely build number.
    * Don't pick a 32-bit image. You may have to resize things to see which ones are 32-bit.
* You can then copy that master image (right-click) to create a working image.

## Windows
The first time you launch an image, it will download a reasonable VM and run it.

## Linux
The first time you launch an image, it will download a reasonable VM and run it.
This was not true for a while, but as of build 1053 images seem to be compatible with the old event model provided by the older VMs.
