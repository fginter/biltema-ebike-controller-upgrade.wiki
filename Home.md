# Biltema / Yosemite e-bike controller upgrade

![resizecom_20240701_200944](https://github.com/fginter/biltema-ebike-controller-upgrade/assets/644401/afb60711-9320-4522-bdd4-a1f57b818737)

## What?

This documents the upgrade of the controller on Biltema's Yosemite e-bike and most likely applies to many similar cheap bikes. It took me some effort to figure everything out, so maybe this will be helpful to someone.

## Why?

The OEM controller on this bike is unpleasant to drive as each pedal assist level is associated with a given speed. The controller runs the motor on full power until the associated speed is reached, and subsequently turns the motor off if you pedal and exceed this speed, giving no assist. This results in an on/off control mode that does not feel natural. This mode is called "speed control". 

**I wanted to achieve a control whereby the pedal assist level is associated with motor output power.** This feels more natural to ride. In the KT controller documentation this mode is called "torque simulation" and online sometimes also "current control".

## How?

The built-in controller is hard-wired and **both the screen as well as the motor controller need to be replaced**. The built-in controller does not have a separate throttle signal either where something like [the Cycle Analyst](https://ebikes.ca/shop/electric-bicycle-parts/cycle-analysts.html) would plug in.

# List of components

I bought everything on Amazon.de in early 2024 for a total of approx 150€. When ordering the parts, it is important to select matching connector types. I went systematically with the round waterproof connectors. This also allowed me to re-use the pedal assist sensor (PAS) as is. On the downside, I was unable to re-use the space in the battery holder freed by the old controller where I could have plugged everything together using the smaller non-waterproof connectors.

## Controller

KT36/48SVPR-ffF10L sine-wave brushless controller, rated at 7A current continuous and up to 15A for short periods. (48€) [Amazon.de](https://www.amazon.de/dp/B0BFFNLM18) The bike's motor is rated at 250W and the battery is a 36V one, so 7A is sufficient at full power.

<img src="https://github.com/fginter/biltema-ebike-controller-upgrade/assets/644401/49e55e28-19a9-4708-b967-c117e36dc84e" width="200" />

## Screen

KT-LCD3 (65€) [Amazon.de](https://www.amazon.de/dp/B08DGQCPL2)

<img src="https://github.com/fginter/biltema-ebike-controller-upgrade/assets/644401/b3865706-746a-4c7e-bae5-8822d9ce341f" width="200" />

## Motor cable

9-pin motor extension cable connecting the motor and the controller (11€) [Amazon.de](https://www.amazon.de/dp/B08DGQCPL2)

<img src="https://github.com/fginter/biltema-ebike-controller-upgrade/assets/644401/4ccc58c3-e6a3-46ad-adb2-938526b09118" width="200" />

## Screen cable

1T5 cable connecting the controller and the screen (23€) [Amazon.de](https://www.amazon.de/dp/B0BMKGRQG2)

<img src="https://github.com/fginter/biltema-ebike-controller-upgrade/assets/644401/c5afca5b-06f7-4b20-bd18-0a6e0dda70b3" width="200" />

# Installation

The installation is remarkably easy, everything basically plugs in using standard connectors. The main challenge is fitting all the stuff on the bike.

## Battery

No changes are needed to the battery itself.

## Battery holder

You need to open the bottom part of the battery holder which houses the motor controller. Unscrew and remove the old controller, and connect the + and - wires of the new controller to the wires that come from the battery port. I used plug-style crimp connectors matching the ones already on the bike and a heatshrink for extra insulation. In addition to the + and - wires, there was a 4-wire connector between the battery port and the old controller. I have no idea of its function and everything works fine without it (both with the original and the new controller).

You can find these plug-style crimp connectors in any hardware store. I do not remember the size, sorry.

<img src="https://github.com/fginter/biltema-ebike-controller-upgrade/assets/644401/019515a0-9399-4ae2-a2d8-1b7a150aa245" width="100" />

## Motor

The motor has a standard 9-pin plug and you simply connect it to the controller using the extension cable.

## Screen

The screen is connected to the controller using the 1T5 cable. That cable is a handful because it has connectors not only for the screen, but also for two brake sensors (unused by me), a front light (I might use it later), and an external throttle (unused by me). Wish I found a cable without all these extra connectors. They need to be waterproofed, so I 3D-printed small plugs and installed them with a heatshrink. You can use any method you like to waterproof the dangling connectors, or find a cable without them.

![resizecom_20240701_201103](https://github.com/fginter/biltema-ebike-controller-upgrade/assets/644401/79bf65f3-b5e3-447e-a67c-00e7fb9948da)

## Pedal assist

The pedal assist sensor that came with the bike has a standard connector and plugs directly into the controller.

![resizecom_20240701_201121](https://github.com/fginter/biltema-ebike-controller-upgrade/assets/644401/a3ee7729-ca94-4ac9-b67b-27e80e4edb9a)


## Controller

I installed the controller on the vertical tube of the bike frame. Here in Finland it needs some extra weather cover, so I designed and 3D printed a box for the controller that fits on the bike frame where the drink holder would normally attach. The box is held with a tape and acts as a "hat" keeping water away. You can find the printable file [on Thingiverse](https://www.thingiverse.com/thing:6681453) and the editable design [in Onshape](https://cad.onshape.com/documents/3f2e240e6cb52b7559e091b3/w/b1c563ab11301a75b1d4e97c/e/4e15da0300c88d59c77f9947?renderMode=0&uiState=6682cd542f30850273bd1385)

![resizecom_20240701_201013](https://github.com/fginter/biltema-ebike-controller-upgrade/assets/644401/24327d1f-65a6-4e4d-aa92-d0fd87fef61e)

# Controller settings

The controller is programmable following the instructions in the [manual of the display](https://download.elecycles.com/manual/Display-Manual/LCD3-display.pdf). Even though both the controller and the motor can exceed the 250W continuous rating temporarily, the owner of the bike did not want me to push the power output and is happy with a max output of about 250W. This means that, at least in theory, the bike can be ridden at full assist without break.

### Wheel size

700C for this bike, yours might vary

### P1 (poles times gear ratio)

I ended up with 89 using the method described in [this video](https://www.youtube.com/watch?v=cbb4MHUd2_4). I do not think that one needs to get this number absolutely right.

### P2 (number of magnets on speed sensor)

6 ... with the default value of 1 the reported bike speed was way too high

### P5 (power monitoring)

15 ... I am not 100% sure what exactly this setting does but found the default 15 to work fine

### C1 (PAS sensor)

07 ... seems to work fine

### C3 (assist level)

08 ... on startup, select the last level used

### C5 (maximum current)

03 ... sets the maximum current to 50% of the controller's max rating, which limits to 7.5A, this is very conservative, safe setting which means the motor hardly exceeds its 250W rating

# Conclusions

The **riding experience on the bike improved dramatically** and is much better than it was with the original setup. There is a **notable extension of battery life** since the bike is usually ridden on a low assist level and own pedalling now counts. As I post this, the bike has ridden 1000+ km with the new setup and there were zero problems with it, everything works as advertised. The controller is well protected by the 3D printed box, and we shall see how the screen fares in the harsh Finnish winter, since the bike is used daily, all year round in any weather.

# Acknowledgements

I found most of the needed information on a myriad of random discussion forum threads and also got some advice from the helpful people at [Akku Tehdas](https://akkutehdas.com/). Thanks!




