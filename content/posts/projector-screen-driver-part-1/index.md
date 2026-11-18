+++
date = '2026-11-12T15:27:07+01:00'
draft = true
title = 'Repair >> Replace'
description = 'How a broken projector screen teaches embedded?'
tags = ['3D modeling', 'zephyr', 'embedded', 'reverse engineering']
categories = ['projects']
+++

## Problem description
You know those projectors screens that you pull down and then they lock and you're ready to watch your favourite series or a movie? Yep, simple thing, but one day it broke, since it wasn't staying in the default position. So obsioulsy I thought that it's something to fix, instead of buying a new one. So, the question is how? 

![projector_screen_driver_wiki](projector_screen_driver_wiki.jpeg)
*Example of such projector screen; photo by mailer_diablo, self-taken (unmodified), licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). [Source](https://commons.wikimedia.org/w/index.php?curid=525127).*

## An Idea
Firstly, there was and idea about a purely mechanical fix, but it seemed like there's more interesting way of not only fixing but improving the screen. 

Few days before that I watched a [video from hoff._world](https://www.youtube.com/watch?v=-LxaNQjBn_s) (🫶) about IR remote control, and is seemed like an interesting idea to tackle since there is a remote anyway to controll the projector. So the plan was: add motor to the screen and control it with an IR remote.

## Execution
There exists an Arduino library - [IRemote](https://github.com/Arduino-IRremote/Arduino-IRremote) - that would be a great solution for the job. But using a option like this would be too easy/boring especially that I wanted to learn something new. Seemed like a perfect opportunity to get my hand on [Zephyr](https://www.zephyrproject.org/). After setting up an enviroment (and small restocking, because it's always nice to have an additional board🫣). I started to research how to solve my problem. At the beginning I had no idea how the remote is communicating with the receiver, but small search drove my attention to the NEC protocol. 

### Decoding
To be sure I hooked up an IR receiver to power and logic analyzer and here you go: 

![IR_remote_logic_analyzer](IR_remote_logic_analyzer.png)
*Captured frame*

![NEC_frame_reference](NEC_frame_reference.png)
*Reference frame from [NEC IR Protocol Datasheet](https://github-wiki-see.page/m/CoreELEC/remotes/wiki/08.-NEC-IR-Protocol-Datasheet)*

Yep, looked like NEC frame (inverted) so, yeah, that's something!

Exactly the format of the frame was:
```
start | address low | address high | command | command inverted
```

So now the question how to decode this frame on using Zephyr? There was a good and a bad news: there is a [driver](https://github.com/zephyrproject-rtos/zephyr/blob/main/drivers/input/input_vs1838b.c) included in Zephyr that does the decoding of NEC packet, but it didn't support the extended version of the frame (which was my case). So I needed to have a deeper look into that.

### Zephyr PR
This resulted in a modified version of the driver with my own implementation of NEC extended packet decoding. Even decided to create a [PR](https://github.com/zephyrproject-rtos/zephyr/pull/116308) with that enhacement! Unfortunately the PR got stale 😢.

But more important was the fact that the decoding worked, so I was ready to assemble all of the parts!

## Putting everyting together
It consisted of combining: 
- `electronics`: mcu board + step-down regulator + stepper motor driver + stepper motor (which I took from an old Ender 3 Pro 🫡).
- `code`: [commit](https://github.com/triplo098/zephyr) with customized IR decoding and [main application](https://github.com/triplo098/projector_screen_driver) logic with motor driving etc.  
- `mechanical assembly`: completely custom mount for the stepper motor with gears assembly designed for the projector screen frame. A big, big shout-out to my mate who designed and printed everyting 💚.

![mess_on_the_desk](mess_on_the_desk.jpg)
*Messy desk in the process of assembly*

## Effect
After quite a few iterations of mechanical design and a bit of code tweaking it came to life!    




## Conclusions
At the end we have a working solution to a real-life problem, that's great! But there is more to it. This project aimed specifically to expose to unknown and it did indeed. Technically it wasn't a "hard" problem but for sure interesting and one that broadened my perspective. Going from "I have no idea how this can work", through understanding that I can do it to finally doing it is greatly rewarding concept. Thanks for sticking by! 🖥️

## AI note
For this project AI model (Claude Sonnet 5.5) was used only for research purposes, not for writing nor for analysis of any code.


### Credits


> A quote

A footnote reference.[^1]

[^1]: The footnote text appears at the bottom of the page.