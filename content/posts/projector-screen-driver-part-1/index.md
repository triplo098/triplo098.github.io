+++
date = '2026-11-12T15:27:07+01:00'
draft = true
title = 'Repair >> Replace'
description = 'How a broken projector screen teaches embedded?'
tags = ['esp32', 'zephyr', 'embedded']
categories = ['projects']
+++

## Problem description
You know those projectors screens that you pull down and then they lock and you're ready to go? Yep, simple thing, but one day it broke, since it wasn't staying in the default position. So obsioulsy I thought that it is something to fix, instead of buying a new one. So, the question is how? 

![projector_screen_driver_wiki](projector_screen_driver_wiki.jpeg)
*Example of such projector screen; photo by mailer_diablo, self-taken (unmodified), licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). [Source](https://commons.wikimedia.org/w/index.php?curid=525127).*

## An Idea
Few days before that I watched a [video from hoff._world](https://www.youtube.com/watch?v=-LxaNQjBn_s) about IR remote control, and is seemed like an interesting idea to tackle since there is a remote anyway to controll the projector. So the plan was: add motor to the screen and controll the it with a IR remote.

## Execution
There exists an Arduino library - [IRemote](https://github.com/Arduino-IRremote/Arduino-IRremote) - that would be a great solution for the job. But using a option like this would be too easy/boring especially that I wanted to learn something new. Seemed like a perfect opportunity to get my hand on [Zephyr](https://www.zephyrproject.org/). After setting up an enviroment (and small restocking ofc) I started to research how to solve my problem. At the beginning I had no idea how the remote is communicating with the receiver, but small search drove attention to the NEC protocol. 

### Decoding
To be sure I hooked up an IR receiver to power and logic analyzer and here you go: 

![IR_remote_logic_analyzer](IR_remote_logic_analyzer.png)
*Captured frame*

![NEC_frame_reference](NEC_frame_reference.png)
*Reference frame from [NEC IR Protocol Datasheet](https://github-wiki-see.page/m/CoreELEC/remotes/wiki/08.-NEC-IR-Protocol-Datasheet)*

Yep, looked like NEC frame (inverted) so, yeah! 

Exactly the format was:
`start | address low | address high | command | command inverted`

So now the question how to decode this frame on using my microcontroller using Zephyr? There was a good and bad news: there is a driver included in zephyr that does the decoding of NEC packet, but it doesn't support and extended version (which was my case). So I needed to have a deeper look into that.

### Zephyr PR
This resulted in a modified version of the driver with my own implementation of NEC extended packet decoding. Even decided to create a [PR](https://github.com/zephyrproject-rtos/zephyr/pull/116308) out of that! Unfortunately the PR got stale 😢.

But even more important though was the fact that the decoding worked, so I was ready to assemble all of the parts!

## Putting everyting together
It consisted of combining: 
- `electronics`: mcu board + step-down regulator + stepper motor + stepper motor driver
- `code`: commit with customized IR decoding and main application logic with motor driving etc.  
- `mechanical assembly`: completely custom mount for the stepper motor with gears assembly designed for the projector screen frame. A big shout-out to my mate who designed and printed everyting 💚.


### Credits

> A quote

A footnote reference.[^1]

[^1]: The footnote text appears at the bottom of the page.