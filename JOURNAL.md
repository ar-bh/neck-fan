---
title: "DIY Neck Fan"
author: "Arjun Bhumula"
description: "A wearable neck fan with two 50mm fans, a custom PCB, and one-button 3-speed control"
created_at: "2026-11-18"
---

# DIY Neck Fan Journal

## Built my circuit in tinkercad
**Time spent: 3h 30m**

### My TinkerCad circuit
Today, I got started on my project by building it in TinkerCad circuits ahead of time. I am building without a breadboard which means that the project will be extremely hands on so this online circuit will be helpful for me to use as reference when I actually build the physical circuit.

![TinkerCad circuit](images/tinkercad-circuit.png)

This circuit uses a MOSFET, 2 DC Motors, a battery supply (which will be replaced with actual recharable batteries in the future, a diode, two resistors, one with 100 ohms resistance and one with 100k ohms resistance, a pushbutton, a slideswitch, and finally an arduino UNO. I will replace the Arduino with the SEEED Xiao ESP32-C3 or something like that; I don't really know the name. I am also using DC motors instead of the fan modules that I plan to buy because TinkerCad doesn't have fans.

The Arduino is fully coded to set up a lot of support for the pushbutton, of course, only when the slide switch is turned on. The first button press actually starts the fan at around 4000 rpm. Pressing it again goes to 6000-7000 rpm and pressing it the third and final time is 9000 rpm. I will probably adjust these numbers to be most useful when I actually see the power of the fan, which is 50x50x10mm.

I also tried building another version of my circuit without code by just using power supply, 2 DC motors and a potentiometer. This circuit works just as well and is more analog than the other one but it wastes a lot of battery and heat, and potentiometers are also pretty ugly.

![Potentiometer version](images/tinkercad-potentiometer.png)

**anyway this tinkercad circuit will be great reference for the future so all the time I spent was worth it**

---

## Made my electrical schematic
**Time spent: 4h 48m**

### Used KiCad to finish my schematic
I can't lie I don't really see the functionality in a schematic as reference to building a circuit in real life because its not as easy to decipher but I guess it did help me a little to understand how the circuit works.

![KiCad schematic full sheet](images/kicad-schematic-full.png)

![KiCad schematic](images/kicad-schematic.png)

### Here is my TinkerCad schematic (it makes it automatically for you) for reference

![TinkerCad schematic](images/tinkercad-schematic.png)

---

## Finished my BOM
**Time spent: 1h 30m**

Not really a lot to say

Not sure why it took a while but **I finished my bill of materials**

a bit more expensive than what I thought, ranging around ~$150

![BOM](images/bom.png)

---

## Parts arrived and first steps
**Time spent: 7h 36m**

### Testing the fans
All my parts finally came in!! The first thing I did was test the Sunon fans, since they're kind of the whole point of the project. I hooked one straight up to my 3xAA battery pack (4.5V), red wire to + and black wire to -. It actually spins and you can feel the air, which was a relief because I was kind of worried 50mm fans would be too weak to even notice. The fans are rated for 5V, so they should be a little stronger on the real board since the MiniBoost bumps the LiPo up to about 5.2V.

These fans only have 2 wires, no speed wire, so I was confused at first about how I'm supposed to control the speed. Turns out the MOSFET just switches the black wire on and off really fast (around 1000 times a second), and the more time it spends on, the faster the fan spins. That's what PWM is. The fan has enough momentum that it doesn't stop between pulses, it just runs slower. That's also why my code has speeds like 120, 180 and 255 out of 255, and a quick full-power kick when it starts so it doesn't stall at low speed.

### Figuring out my breadboard
Next I wanted to actually understand how my breadboard works, because the power rails don't line up with the rows at all. My breadboard has 30 rows, and the rail holes are in little groups of 5, 4, 5, 5, so I had no idea what was connected to what.

I didn't have any LEDs yet, so I used my micro:bit as a light to test which holes were connected. My computer doesn't detect my micro:bit anymore (I tried different cables and stuff), so I can't code it, but it still turns on with whatever program was already on it, so it works as an "is power getting here" light.

What I figured out:
- Each row is 5 holes that are connected, and the other side of the middle gap is a completely separate 5 holes
- The power rails run the whole length of the board, but **they aren't connected to the rows at all unless you add a jumper wire**
- The groups of 5, 4, 5, 5 are just spacing, the rail is still one long strip

So the way it works is power pin → its row → jumper → rail, and then anything can take power from anywhere on the rail.

### Battery packs
I also had a 3-battery holder and wanted to use it for the micro:bit, but 3 AA is 4.5V and the micro:bit only takes about 3V. I learned you can't just leave one slot empty because the batteries are in series, so an empty slot breaks the whole circuit. You have to bridge the empty slot with a wire. So now I use 2 batteries (3V) for the micro:bit and 3 batteries (4.5V) for the XIAO and fans.

### Slide switch circuit
Then I made a simple circuit where the battery goes through a slide switch to the micro:bit, so flipping the switch turns it on and off. The switch has 3 pins: the middle pin is the input, one side pin goes to the micro:bit, and the other one just isn't used.

I was confused why the switch doesn't need a ground wire, but it's because a switch doesn't actually use any power. It's basically a door in the wire. The micro:bit has its own ground going back to the battery, which completes the loop, and the switch just opens or closes that loop. This is the same idea as the power switch on my neck fan PCB.

### Using the XIAO as a power supply
This is where I spent the most time. I wanted to put my XIAO on the breadboard and use its 3V3 pin to power the micro:bit.

Getting the XIAO on the breadboard was already annoying. The header pins were really hard to push in, and I had to make sure the XIAO was straddling the middle gap (I put it in columns b and f) so the pins on each side weren't shorted together. The pins on the right side go 5V, GND, 3V3 from the top.

First, I put 3V (2 AA) into the XIAO's 5V pin and it didn't turn on at all. Then I tried 4.5V (3 AA) and it worked. Turns out the XIAO has a regulator that turns the input into a steady 3.3V, and it needs more than about 3.6V going in to do that. So 3V just wasn't enough.

Then I tried powering the micro:bit from the 3V3 pin's row, and it just would NOT work, even though touching the wire right on the pin worked fine. I can't lie I was so confused. I checked that it was the right row and the right side of the gap and everything. It turns out **the header pins aren't soldered, so they don't really touch the XIAO's copper pads**. They just sit in the holes. It only worked when I pulled the left side out and the XIAO tilted, which pushed the right side pins against the pads lol. So I'm going to have to solder headers onto one of my spare XIAOs.

At one point the micro:bit was even turning on from the XIAO's GND row, which should be impossible. It happened because the XIAO's GND pin wasn't actually connecting, so the power was going through the XIAO and then through the micro:bit to get back to the battery. Basically they were in series and splitting the voltage. Definitely not how it's supposed to work. Every board's GND has to go straight back to the battery's negative.

The XIAO's red light also kept blinking the whole time, which freaked me out. It's just the charger looking for a LiPo on the battery pads underneath the XIAO. Since my AA pack goes into the 5V pin and not the battery pads, the charger thinks there's no battery. It doesn't take any power away from the 3V3 pin so it's fine.

![Breadboard with XIAO and micro:bit](images/breadboard-xiao-microbit.jpg)

![Full breadboard setup](images/breadboard-setup.jpg)

### Nucleo + motor shield
I also found out I have an STM32 Nucleo board and an X-NUCLEO-IHM12A1 motor shield. The Nucleo has female headers so jumper wires actually stay in, which is way better than my unsoldered XIAO for breadboard stuff. It can also be programmed in Arduino IDE with the STM32 boards package, and it has its own LED and button built in.

The motor shield can drive 2 DC motors on low voltage (around 1.8V to 10V), so my 4.5V battery pack works with it. The fans can go on the A+/A- and B+/B- terminals and the shield does the PWM switching, so I can test the fan speeds and my button code without soldering the MOSFET yet.

### Other stuff
- Changed my Digi-Key order to get 5 single JST sockets instead of a whole connector kit. I'm soldering the fan wires straight to the board, so I only really need one socket for the battery, and the rest are spares.
- Added an LED kit so I finally have something to light up besides the micro:bit
- Started my GitHub repo with my README and schematic

anyway I learned way more about how power actually flows than I expected. Next I'm going to test the button and fan speeds with the Nucleo and motor shield, and solder headers on one of my spare XIAOs so it actually works on a breadboard
