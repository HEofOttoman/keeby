# First Journal!
|Name|Kai Board|
|---|---|
|Author|Henry W|
|Total Hours|~15+|

## 21-22 July 26 - ~1-1.5hr
![210726](<assets/210726.png>)

I have begun writing this journal. Installed marbastlib. Don't have a plan for my design yet, should probably think about that soon. Put down the basics of the schematic I think I'll use. Some labels here and there. Drawing schematics is just so satisfying, yk?

The next day I worked on the columns more. Tried the first import to the pcb.
![i should get a plan](<assets/planpls.png>)

## 1 September 26 ~2.5hrs
Oh boy, it's been a while. Keeb's ending in a 30 days so I should really get cracking! I've been going back to the drawing board, since I probably really need to figure out a layout before going anywhere else at this stage. I opened a new document in Krita for hardware ideas, which is probably bad for efficiency and other methods exist, but idk. I like the compact design of [this keyboard by Tap](https://hackclub.slack.com/archives/C0ATP7MTNPJ/p1784718798722599) specifically because of the way the arrow keys are compacted with the rest of the layout. 

From my design ideas, the calculations have yielded ***87(75%)-98(96%)*** keys layedout compactly! I think that's all I need to know to start working on my PCB!

![planning 1](<assets/planning1.png>)![planning 2](<assets/planning2.png>)

One of the things I also thought about (but didn't really need to at this stage come to think about it) was [keyboard mounting styles](https://www.monsgeek.com/blog/comprehensive-guide-to-keyboard-mounting-styles/).

- OH yeah also I wanted to add a USB hub like Geg-Tech's one.
- YES! 19.05/8mm grid is important.
- NRF52840

## 2 September 26 5hrs
![1718020926](assets/1718020926.png)

Continued assigning rows/columns. Moved to reassigning things, my head hurts a LOT. The switches look nice and all layed out, but the key layout is different to what it should be. VERY MUCH SO.

I started using KBplacer somewhere this time here

## 28 September 26 4hrs
From last time I worked on this keyboard, I figured out I needed to delete an entire column, that being column 15.

This is giving me a headache. I am close though. Only like 1 key away from this layout is correct.
![almost there](<assets/Schematic 2026-09-28 195109.png>)
I think I narrowed it down to SW56 in that image
And now, this works!! Much less messy ![and now, this works!!](<assets/Fixed Schematic 2026-09-28 203737.png>)

![pcb](<assets/pcbwork.png>)

I proceeded to spend a long time rotating the diodes. Then rotating. Then routing.

It was here I realised that I realised I connect col_13 to the pi twice :praying:

I came across a weird issue where my keyboard edge cuts is completely busted. 

## 29 September 26 ~4hrs
I then realised it was because of a miniscule edge.cuts object.

From Kbplacer's placement that was mostly correct, there was a problem with the placement of the switches..
![alt text](<assets/columnproblems.png>)
Now I start writing down parts for the BOM because why not. I have 67 keys and diodes. 

It is about this time I probably decide against using an LED to reduce battery usage.

I am using 301230 (301230 means 3.0 x 12 x 30 mm) Li-Po batteries, because they sit flush and fit snugly between two 4.5mm tall machine pin sockets (per [this guy](https://github.com/joric/nrfmicro/wiki/)).

Annotate schematic being a lil silly and putting components out of wack. 

![new parts?](<assets/superminiandother.png>)

I started looking for a pinout to the Supermini to help me wire the nrf to the gpio 
![https://github.com/pdcook/nRFMicro-Arduino-Core](https://raw.githubusercontent.com/pdcook/nRFMicro-Arduino-Core/main/supermini_nicenano.png) The locations of the Bat+ & Bat- pins are something I need to look out for

This, is where I come across a design dilemma. The Supermini has the exact amount of pins I need for my keyboard matrix, but one extra pin & nothing else; I can't add the other things I wanted: not the LEDs, the rotary encoder, nor the joystick.

I could also resize the board, but I can't move onto cad from there. 
I could then work on the firmware instead, but I still don't know if I want to use ZMK as opposed to RMK because rust is coolio

## 30 September 2026 5Hrs
*Keeb ends in less than a day... I must lock in.*

I proceeded to spend time assigning 3d models to each of these switches and all the stabilisers. I then added the mounting holes. 

Cue trying to start firmware on the side.

I also decided to move the mcu from the side to the top.

It is here that I then realise I somehow mislabeled the rows so that it's ROW0, ROW1, then straight to ROW3. I hope trying to fix this doesn't break anything...

I have decided on the board dimensions of 119.5 x 315 mm

Now I rearrange pins on the board to simplify routing

I then also added some art
![keyboard art](<assets/kaiboardart.png>)

Now, to connect the IO expander. SDA & SCL are the two pins I need, but the pinouts for the nrf52840 supermini featuring SDA/SCL seems to be inconsistent..
![one pinout](https://cool-web.de/nrf/images/nrf52840-pinout.webp) ![and another i found](https://i.redd.it/ieuuneace28f1.png)
Apparently the SDA/SCL pins for the nrf52840 is defined in the firmware, something something duplex matrix. I'm still unsure though, this is a massive risk if I wire it wrong so I should probably get the supermini devboards to test first before the pcb. Fingers crossed you're right gorkie

## 1 October 2026 - 4.5 hours
I decided to switch & shift the positions of the joystick & EC11, so it feels more 'natural' in my own imagination, though it makes the EC11 much harder to wire (being that it points to the other side). I am doing some messy routing, finally wiring the MCP23017 correctly to the ie. VSS/GND VDD/3.3v. 

Anyway it's almost 30 September 11:59PM EST, I should REALLY get to finishing it up.
I then exported a quick bom from KiCad, the PCB one. I speedran a case, still not my best work. The pcb still needs a bit of routing and shifting around to make it all efficient.

![Case Render](<assets/Screenshot 2026-10-01 165726.png>)

## 11 December 2026: Documentation - 2 hours
So, a few wow things have happened. 

Keeby got left in the dark by its sponsor and orgs. 8 day interlude after Keeby ended, forms still  open. A *meta* post was made, and a few days later the org returned to DM me and a few others to reject my project requesting bom.CSV changes. Wowie this got merged into the wonderful hardware program called Fabricate. I have a lot more time now so I can maybe make this look better and actually work with all the features I would ever want???

So I should probably start adding links/prices to the bom. then actually make switch decisions.

Doing that for a bit..

Yeah I'm still polishing the bom for an unfinished keyboard rn 🥀. It is December 14, and I have just decided to move everything about the BOM to a Google Sheet from an idea planted to me by fabricate submission guides. It's easier to maintain than markdown now.
It is far more than 3 hours now.
[screenshot of sheets]
