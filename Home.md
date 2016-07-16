Welcome to Alain LM's Arduino wiki!

# LEDEffects

An Arduino library to handle multiple LEDs in parallel without blocking the Arduino.

Turn on, off, blink, either permanently or during a given time.

Works with the millis() timebase, expressed in milliseconds.
As this is an "unsigned long" (32 bits) variable type, this allows to get an absolute timebase lasting about 50 days, which is sufficient for non permanent applications.

# Install and Import
## Manual installation:
Create a "LEDEffects" folder in your Arduino "libraries" folder. To identify this location open "File -> Preferences".
Unzip all files into that folder.

##Installation from Arduino IDE:
Select "Sketch -> Include Library -> Add .ZIP libraries" and select the ZIP file that contains the "LEDEffects" library.
This will create a folder in the Arduino "libraries" folder and unzip all files in it.
You may wish to rename that folder into "LEDEffects" without version number and other prefix for clarity. Changing the folder name has no incidence on the Arduino IDE, nor on compilation.

##To use the library:
Select "Sketch -> Include Library -> LEDEffects" to import the library to your sketch. An "#include << LEDEffects.h >>" line will appear at the top of your sketch.

