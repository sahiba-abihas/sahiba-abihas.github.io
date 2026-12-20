---
layout: page
title: Nexteer Embedded Coding Challenge
description: A five-phase Arduino puzzle simulation (2024)
img: assets/img/project-nexteer.jpg
importance: 2
---

**[GitHub repo](https://github.com/sahiba-abihas/Nexteer-Embedded-Coding-Challenge-2024)**

For Nexteer's 2024 Embedded Coding Challenge, I built "STARMAP": an Arduino simulation that runs through five puzzle phases, using real hardware to get from one phase to the next. Before this, I didn't know what a serial monitor was.

<div class="row justify-content-center">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/project-nexteer.jpg" title="The finished breadboard" caption="The finished build: an Arduino, LCD, IR remote, joystick, servo, shift register and LEDs" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

**How it works**

You press a button to start, then enter an ID with an IR remote. After that, each phase hands off to the next:

1. **String parsing** of messages from the challenge server, which the board talks to over Wi-Fi through an ESP-01 module.
2. **Decoding an angle** with modular arithmetic, then sweeping a servo to it.
3. **Joystick directions** entered step by step.
4. **A number puzzle,** a lot like Wordle. My solver keeps a 2D array of every digit that could still go in each position (`bool possible_digits[6][10]`) and rules digits out after each round of feedback.
5. **An 8-digit location code** shown on LEDs through a 74HC595 shift register, since I'd run out of Arduino pins.

**Things I learned the hard way**

- Servos can't actually reach a full 180°, so mine work best between 5° and 175°. Mine also jittered randomly at startup, so I only attach it while phase 2 is running.
- I found a mistake in the challenge's own phase 2 spec: its algorithm gave −91 (mod 181) when the answer should have been 90.
- IR remote libraries were a mess. The ones in the examples didn't match my kit, so I ended up installing a 2009 version by hand.
- Debugging hardware is like debugging code, except parts get hot. Always plug in ground first. And yes, at one point the breadboard came unstuck and I had to redo all the wiring.
