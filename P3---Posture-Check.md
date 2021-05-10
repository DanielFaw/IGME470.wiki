## Goal
My goal with this project is to fix the questionable posture I have from sitting at my computer all the time, which became even more after quarantine started. I want to resolve this by using a light sensor to detect when my upper back is flat against my chair, which would keep a solid green LED lit when my posture is good, and a make a red LED solid when it isn't. A second input will be a button to press when I want this turned on/off, but ideally it would detect when I am sitting at my chair so I don't forget to turn it on. The Arduino will communicate this over WiFi and creates a website to turn the screen green or red as well.

## Images

This is my chair, which lets a good amount of light through to be picked up
<br>
<img src = "https://cdn.discordapp.com/attachments/768656920977735744/841423017015640104/image2.jpg" width="400" height=400>


This is the arduino setup itself, since I couldn't think of a way to have a pressure sensor that would be at least mildly comfortable and not put any parts at risk

<br>
<img src = "https://cdn.discordapp.com/attachments/768656920977735744/841423016645623818/image1.jpg" width="400" height=400>


And finally, this is the sensor setup right behind me

<br>
<img src = "https://cdn.discordapp.com/attachments/768656920977735744/841423016277049365/image0.jpg" width="400" height=400>


## Code
[this is the code](https://create.arduino.cc/editor/robertfaw/6ada993f-b58b-4975-9f3b-057274b1b7a5/preview) for the project, and it was pretty wonky. Sometimes the internet part would work, sometimes it wouldn't, and honestly I can't really figure out why. I adopted this from the WiFi connection tutorial and just changed the HTML part to display my needs.

## Issues

One of the issues I had was mentioned up above: I couldn't get the webpage to display sometimes when testing. The webpage itself is just a basic green/red background and nothing else, but for some reason in my code it wouldn't always display.
I also sadly couldn't get a good way to detect when I was sitting down, which would have made this whole thing a lot better and more practical I think.

