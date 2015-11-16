#core.h#

##Definitions##
###Buttons###

* LEFT_BUTTON
* RIGHT_BUTTON
* UP_BUTTON
* DOWN_BUTTON
* A_BUTTON
* B_BUTTON

###Screen###

* WIDTH 128
* HEIGHT 64

X and Y positions start at 0, so the bottom right corner of the screen is at is X = 127 and Y = 63

###Pixel###

* WHITE - lit pixel
* BLACK - unlit pixel
* INVERT - toggle pixel lit/unlit

##Classes##

###setup()###

###idle()###
This puts the CPU in "Idle" sleep mode.  You should call this as often
as you can for the best power savings.  The timer 0 overflow interrupt
will wake up the chip every 1ms - so even at 60 FPS a well written
app should be able to sleep maybe half the time in between rendering
it's own frames.
 
See the Arduboy class nextFrame() for an example of how to use idle() in a frame loop.

###boot()###

