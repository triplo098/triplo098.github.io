+++
date = '2026-11-12T16:23:56+01:00'
draft = true
title = 'Framework FT232H expansion card'
tags = ['Framework Laptop', 'ftdi', '3D modeling', 'PCB']
description = 'Designing a custom Framework Expansion Card'
categories = ['projects']
+++



![pcb_without_cover](pcb_without_cover.jpg)
*The FTF232H expansion card*

## Idea
Since a few years I'm happy owner of a Framework Laptop 13. One of the few things great about it is the concept of interchangeable expansion card, which allows to customize your I/O ports. There are projects that utilize that, such as: [DongleHider+](https://github.com/LeoDJ/FW-EC-DongleHiderPlus), [rp2350-gpio](https://github.com/semitov/rp2350-gpio-card) [^1] and the most recent one [FramePico2 Expansion Card](https://community.frame.work/t/framepico2-expansion-card-an-all-purpose-development-debug-and-security-tool-soon-available-on-crowd-supply/84842).

One day I though that it would be really cool to drive addressable LEDs directly from my Framework laptop, so I researched my options. Thing that cought my eye was an Adfruit FT232H board, which was described as follows:

> The FT232H breakout is like adding a little swiss army knife for serial protocols to your computer! [^2]

The chip itself looked like a wise choice for the job - USB to Multipurpose UART/FIFO IC. But there was a small "obstacle", I never designed a PCB before...

## Schematic and PCB
After watching some KiCAD videos[^3] and I started failing and learning. Many web searches later, hours spent on staring at the schematic, reading datasheets and looking for the components I had something that resembeled a PCB. I the meantime I talked to [my collegue](https://github.com/Flipp4) from work who's a complete electronics freak and he agreed to review my work 👊🏻. Actually he recorded 50 minutes guide how the board can be improved, crazy!

Through struggles I managed to apply most of the things from the review and prepare a a first version v1.0 ready for production.

## 3D case modeling
Framework provided a reference desings on their [GitHub](https://github.com/FrameworkComputer/ExpansionCards), so the modification was an easy part. I imported file to FreeCAD and tweaked them.

![usb_to_multipurpose_with_case](usb_to_multipurpose_with_case.png)
*Render of an expansion card*

## Demos

Putting everything together was a great milestone in the process since I was working on the board for a few months. Seeing something like this comming to life was just incredible!

![framework_logo_and_card](framework_logo_and_card.jpg)
*Assembeled FT232H expansion card*

Here are some example applications for the card:
#### LED strip backlight
{{< video src="backlight_demo.mp4" >}}
*Backlight demo - [source video](https://www.youtube.com/watch?v=jar2eqeMNjc)*


#### I2C light sensor
{{< video src="i2c_demo.mp4" >}}
*I2C demo - [LTR-303 Light Sensor](https://www.adafruit.com/product/5610)*


#### UART bridge
{{< video src="uart_demo.mp4" >}}
*UART demo - sent command to start LED blinking*


#### SPI eink display
{{< video src="spi_demo.mp4" >}}
*Eink display driven by SPI*


## Repo
The technical part of the project is available in the [repo](https://github.com/triplo098/USB-to-Multipurpose-Framework-Expansion-Card) 🫡.


## Problems


## Conclusions


## References

[^1]:  https://framewiki.net/expansion-cards
[^2]: https://www.adafruit.com/product/2264
[^3]: [KiCad Tutorial | Beginning to End playlist](https://www.youtube.com/watch?v=vLnu21fS22s&list=PLUOaI24LpvQPls1Ru_qECJrENwzD7XImd&index=1)