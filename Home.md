# Overview
Block diagram here...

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
