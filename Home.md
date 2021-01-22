# Overview
![Slide2](https://user-images.githubusercontent.com/43499190/74607421-107a7a00-5096-11ea-8325-29533f2b5cce.jpg)
![Slide3](https://user-images.githubusercontent.com/43499190/105525596-89b71f80-5c9e-11eb-83c9-36dd5eb5200b.jpg)

The heart of this project is the Raspberry Pi.  It uses I2C to talk to the camera sensor, periodically grabbing temperature data from it.  It then uses an image transformation and sends display pixels to the RGB matrix.

The color range of the pixels can be controlled through WiFi.

## IR Camera
The IR camera takes an 8x8 pixel picture.  Each pixel has an 8-bit "temperature", where 0 is cold and 255 is hot.
When queried by the Pi, the camera sends 64 pixels worth of data over I2C.

## Image Transformation
Since our display is 64x64, we can use a technique called "Bicubic Interpolation" in order "stretch" our 8x8 pixels to fill a 64x64 plate.  We're using the Python Imaging Library (PIL) to do this...basically, it decides each target pixel's color by looking at the surrounding pixels of the source image.

## RGB Display
After applying the transformation, we'll use the RGB Matrix library to send the 64x64 image to the matrix.  The Pi talks to the display via a 16-pin "Hub75" ribbon cable.  Why the two extra chips on the daughter board rather than just connecting directly?  The Pi's GPIO signals are 3.3v, but the RGB matrix expects 5v.  Those chips convert the 3.3v Pi signals to the 5v signals the Matrix expects.

## Color Control
In order to map "temperature" to color, we have two bounds:  a cold bound, and a hot bound.
* Pixels at or below the cold bound are mapped to blue
* Pixels at or above the hot bound are mapped to red
* Anything in between is interpolated, going through the yellow/green scale (rather than purple)

The display has picked some default values, but here are some notes on adjusting the cold and hot bounds.  Color is mapped as follows:
* Raising the low bound raises the temperature at which pixels are considered to be blue.  Think of this as making your background "more blue"
* Lowering the low bound lowers the temperature at which pixels are considered to be blue.  Think of this as making your background "more green"
* Raising the high bound raises the temperature at which pixels are considered red.  Think of this as making your subject "more green"
* Lowering the high bound lowers the temperature at which pixels are considered red.  Think of this as making your subject "more red"
* Your color "dynamic range" is the space between the cold bound and the hot bound.  A bigger space here shows more pixel variation, while a smaller space shows less.

We use the MQTT protocol over WiFi to set these bounds.  You can see a breakdown of the protocol in the readme [here](https://github.com/gsalaman/ir_cam/blob/master/README.md), or you can just use the web application here to adjust the bounds.
