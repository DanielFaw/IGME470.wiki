My experience goal for this is to let the user see which axis they are moving their accelerometer in, or show how fast they're going in all directions. I plan to do this using 4 LEDs, an accelerometer, and a switch. 

The switch will be there to toggle the modes between direction and combined force, which will be indicated by the white LED being on/off respectively.
The red/green/blue LEDs will either show the direction of movement in terms of x/y/z, or show the amount of force being imparted, where little to no force has all of the LEDs being off, small force being red, medium force being red and green, and a large force being all 3 lit up at the same time. 

Before starting, I feel like the hardest issue to tackle would be calibrating the accelerometer to not be super finicky.



![](https://cdn.discordapp.com/attachments/768656920977735744/816787311140274266/IMG_3780.jpg)

I used the DFRobot LEDs because there will be a lot of moving around due to the accelerometer, and I didn't want an LED to get bent if some weird movement happened. This was a good idea too; there is a LOT of sporadic movement to get the accelerometer to pick stuff up, and I almost hit the breadboard a few times while testing this.

It ended up working exactly as planned, although it is a little sensitive, so at least my initial assumption about it being finicky was correct.

Here is the video demonstrating the result. I recorded it a few times, but I think it's camera shy, because it didn't work as well as it did when I was testing it before.
https://youtu.be/ArXU2nshLt8

Here is my code
https://create.arduino.cc/editor/robertfaw/0dab2061-e668-47ee-8367-619e7afb348e/preview


