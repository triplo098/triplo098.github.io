+++
date = '2026-12-07T15:27:07+01:00'
draft = false
title = 'Repair >> Replace'
description = 'How a broken projector screen teaches embedded systems?'
tags = ['zephyr', 'embedded', 'reverse engineering', '3D modeling']
categories = ['projects']
+++

## Problem description
You know those manual projectors screens that you pull down, and then they lock into place, and you're ready to watch your favourite show or a movie? Simple mechanism, but one day it broke, since it wasn't staying in the down position. Naturally, my first instinct was to fix it rather than but a new one. The only question was how? 

![projector_screen_driver_wiki](projector_screen_driver_wiki.jpeg)
*Example of such projector screen; photo by mailer_diablo, self-taken (unmodified), licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). [Source](https://commons.wikimedia.org/w/index.php?curid=525127).*

## An idea
At first, there was and idea for a purely mechanical fix, but it seemed like there's more interesting way of not only repairing but upgrading the screen. 

A few days earlier, I had watched a [video by hoff._world](https://www.youtube.com/watch?v=-LxaNQjBn_s) (🫶) about IR remote control, and is seemed like an interesting idea to tackle since there is a remote anyway to controll the projector. So the new plan was: add a motor to the screen and control it via an IR remote.

## Execution
There exists an Arduino library - [IRremote](https://github.com/Arduino-IRremote/Arduino-IRremote) - that would have been a great solution for ththis. However, taking the easy route felt a bit boring, especially since I wanted to learn something new. This seemed like a perfect opportunity to get my hands on [Zephyr](https://www.zephyrproject.org/). 

After setting up my enviroment (and doing a little hardware restocking, because it's always nice to have an extra dev board lying around 🫣), I started researching how to solve my problem. At first, I had no idea how the remote is communicating with the receiver, but a bit of digging pointed me toward **the NEC protocol**. 

### Decoding
To be sure I hooked an IR receiver up to power and logic analyzer and got this: 

![IR_remote_logic_analyzer](IR_remote_logic_analyzer.png)
*Captured frame*

![NEC_frame_reference](NEC_frame_reference.png)
*Reference frame from [NEC IR Protocol Datasheet](https://github-wiki-see.page/m/CoreELEC/remotes/wiki/08.-NEC-IR-Protocol-Datasheet)*

Sure enough, it looked like an inverted NEC frame - so, that's something!

Specifically, the frame format was:
```
start | address low | address high | command | command inverted
```

Next question: how to decode this frame on using Zephyr? I ran into some good and some bad news. The good news was that Zephyr already includes a[driver](https://github.com/zephyrproject-rtos/zephyr/blob/main/drivers/input/input_vs1838b.c) for the NEC packet decoding. The bad new was that it didn't support the **extended** version of the frame (which was my case). So I needed to have a deeper look into that.

### Zephyr PR
This led me to modify the driver with my own implementation of NEC extended packet decoding. I even decided to submit a [PR](https://github.com/zephyrproject-rtos/zephyr/pull/116308) with that enhacement! Unfortunately the PR went stale 😢.

More importantly, though, the decoding worked, which meant I was finnaly ready to all the pieces together.

## Putting everyting together
The final build combined three main parts: 
- `electronics`: mcu board + step-down regulator + stepper motor driver + stepper motor (salvaged from an old Ender 3 Pro 🫡).
- `code`: [commit](https://github.com/triplo098/zephyr) with customized IR decoding and the [main application](https://github.com/triplo098/projector_screen_driver) logic for motor control. 
- `mechanical assembly`: completely custom stepper motor mount and gear assembly designed for the projector screen's housing. A huge shout-out to my mate who designed and 3D-printed everyting 💚.

![mess_on_the_desk](mess_on_the_desk.jpg)
*Messy desk during the assembly process*

## Final effect
After quite a few iterations of mechanical design, reprinting the part and a bit of code tweaking, it came to life!    

{{< video src="projector_screen_demo.mp4" >}}
*Working demo with 4x speed*


## Conclusions
In the end, we have a working solution to an real-life problem, which is great on its own! But there is more to it, the real win was the process itself. This project aimed specifically to expose to unknown and it did indeed. Technically it wasn't an overly "hard" problem, but for sure an interesting one that broadened my perspective and skillset. 

Going from "I have no idea how this works", to figuring out how to approach it, to actually building it is a deeply rewarding feeling. Thanks for reading! 🖥️