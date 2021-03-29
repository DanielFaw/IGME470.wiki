For this project my goal was to have a sound sensor pick up noise levels, and sustaining a high noise level would make the LEDs blink faster and faster, and when the noise drops below a certain point the LEDs would slow back down until you started screaming again.

I originally tried for hours to get this to work, to no avail. The most information I could get out of this thing was a series of random numbers. Ultimately, I just plugged it in the wrong way (lol), and so it now works. Here is the diagram and the code.

![](https://cdn.discordapp.com/attachments/768656920977735744/826207018439147610/IMG_3867.jpg)

https://create.arduino.cc/editor/robertfaw/ba6ebecc-c7b0-4411-b112-4ed9def2a23b/preview

Other than the hardships of unknowingly making a rookie mistake, I only had one small problem with this project, and I think I fixed it rather nicely.
Even with sustained noise, the sound sensor would sometimes give a 0, which would break the cycle and make the lights restart. To fix it I just added in a few 'forgiveness points' where the value could be below a certain threshold for a small amount of time (4 ticks worked best for me) and not have the blinking reset.

I could imagine the opposite of this being in some sort of art museum controlling the lights in the room, where screaming (or just talking loudly) would make the lights flicker, slowly flickering faster and faster until they're completely off. I definitely annoyed my parents with this one!