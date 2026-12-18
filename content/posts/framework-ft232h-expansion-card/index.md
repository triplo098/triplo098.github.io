+++
date = '2026-12-17T16:23:56+01:00'
draft = false
title = 'Framework FT232H Expansion Card'
tags = ['Framework Laptop', 'FTDI', '3D modeling', 'PCB', 'UART', 'I2C', 'SPI']
description = 'Designing a custom Framework Expansion Card'
categories = ['projects']
+++


{{< columns ratio="1:1" >}}

![framework_logo_and_card](framework_logo_and_card.jpg)

|||

![pcb_without_cover](pcb_without_cover.jpg)
{{< /columns >}}
*The FT232H expansion card*



## Idea
For the past few years I've been happy owner of a [Framework Laptop 13](https://frame.work/pl/en/laptop13). One of the few things great about it is the concept of interchangeable expansion card, which allow you to customize your laptop's I/O ports. There are already some interesting projects that take advantage of this, such as [DongleHider+](https://github.com/LeoDJ/FW-EC-DongleHiderPlus), [ESP32-S3 Expansion Card](https://www.youtube.com/watch?v=IML9c_MsyQU), [^1] and [FramePico2 Expansion Card](https://community.frame.work/t/framepico2-expansion-card-an-all-purpose-development-debug-and-security-tool-soon-available-on-crowd-supply/84842).

Ever since I got my laptop, I've wanted to create a custom module.

I stumbled upon a video by Jeff Geerling [This is not a Framework Laptop
](https://youtu.be/OkFfTK8S00c?t=869) which featured an [rp2350-gpio](https://github.com/semitov/rp2350-gpio-card) expansion card drivng a single LED diode. The idea stuck with me.

One day, I thought it would be really cool to drive addressable LEDs directly from my Framework laptop and use them to create ambient backlight. I started researching the available options, and one thing cought my eye was the Adfruit FT232H board, which was described as follows:

> The FT232H breakout is like adding a little swiss army knife for serial protocols to your computer! [^2]

The chip itself seemed like a good fit for the job: USB to Multipurpose UART/FIFO IC. There was, however, one small obstacle: I'd never designed a PCB before...

## Schematic and PCB
After watching some KiCAD videos[^3], I started experimenting, making mistakes and learning along the way. Many web searches later, after hours spent on staring at the schematic, reading datasheets and hunting for the components, I finally had something that resembled a PCB. 

IN the meantime, I reached out to [my collegue](https://github.com/Flipp4) from work who's a complete electronics freak and he agreed to review my design 👊🏻. He actually recorded a 50-minute guide how the board could be improved. Crazy!

After working through the feedback and applying most of the things from the review, I managed to prepare the first revision v1.0 for production. 


## 3D case modeling
Framework provided a reference desings on their [GitHub](https://github.com/FrameworkComputer/ExpansionCards), so the modification of enclosure turned out to be the easy part. I imported file into FreeCAD and tweaked them a bit to fit custom board.

![usb_to_multipurpose_with_case](usb_to_multipurpose_with_case.png)
*Render of an expansion card*


## Result

Putting everything together was a major milestone in the project. I'd been working on the board for several months, so seeing it finally come to life and holding it was just incredible feeling!

After all that work, it was time for the moment of truth:
```bash
lsusb | grep -i "ft232"
Bus 001 Device 028: ID 0403:6014 Future Technology Devices International, Ltd FT232H Single HS USB-UART/FIFO IC
```

The board was successfully detected on the USB bus and there was no magic smoke. I honestly didn't expect it to work on the first try, especially considering this was was a v1 of my very first PCB design! 


### Intercafing with the FT232H
I found two ways to interface with the chip:
1. Using FTDI's official [D2XX drivers](https://ftdichip.com/drivers/d2xx-drivers/), which provide direct access to USB device through a DLL. [^4] 
2. Using [PyFtdi](https://eblot.github.io/pyftdi/), a Python library that allows you to control FTDI devices directly from Python. 

Both approaches have their advantages, but PyFtdi turned out the be particularly convinient for quick prototyping and building demos.

### Demos
Here are some of the use cases.

#### LED strip backlight



{{< columns ratio="1:10" >}}

First of all, there is a demo based on the idea that started this whole project - ambient LED backlighting. 

The application captures the current X11 frame displayed on the screen, resizes, flattens its pixel data and calculates values needed for addressable [WS2812B](https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf) LED strip. At the moment I was hooked, knowing that my Framework is truely unique.

|||

{{< video src="backlight_demo.mp4" >}}
*Backlight demo - [source video](https://www.youtube.com/watch?v=jar2eqeMNjc)*

{{< /columns >}}


It's cool but why stop here? There was more potential to explore. The next idea was to use the card for something more functional, such as I2C sensor. This required a simple to a JSH-SH cable - connecting 3. and 5. pin of the U3 header and making sure that one end fits [Qwiic connector](https://www.sparkfun.com/qwiic). The sensor measures visible light and IR, allowing the application to calculate illuminance.

#### I2C light sensor
{{< video src="i2c_demo.mp4" >}}
*I2C demo - [LTR-303 Light Sensor](https://www.adafruit.com/product/5610)*

Another idea was to use the expansion card as a UART bridge. For this demo, I connected GND, TX and RX connected to a Nucleo dev board, which responds to commands sent via UART. In this case blinking the green LED.

#### UART bridge
{{< video src="uart_demo.mp4" >}}
*UART demo - sent command to start LED blinking*

That's a real UART bridge built right into your laptop! 

There was one more use case worth checking out - acting as a SPI master. I attached a JST-SH to goldpin adapter and connected a [breakout board](https://www.seeedstudio.com/ePaper-Breakout-Board-p-5804.html) to small  2,13-inch [e-paper display](https://www.waveshare.com/2.13inch-e-paper.htm). Here is the result:


#### SPI eink display
{{< video src="spi_demo.mp4" >}}
*Eink display driven by SPI*

How cool is this?😯

## Repo
The technical details are available in the project [repository](https://github.com/triplo098/USB-to-Multipurpose-Framework-Expansion-Card). I hope you'll find it useful. If you'd like to contribute to the project in any way feel free to open a PR there!


## Conclusions
To be honest, I didn't expect the project to turn out this well. I'm suprised, tired, but above all, happy that I managed to something new, interesting and useful.🤖

A huge thank you to everyone who supported me and helped along the way. Take care! :)

## References

[^1]: [Framewiki - Expansion Cards](https://framewiki.net/expansion-cards)
[^2]: [Adafruit FT232H Breakout](https://www.adafruit.com/product/2264)
[^3]: [KiCad Tutorial | Beginning to End playlist](https://www.youtube.com/watch?v=vLnu21fS22s&list=PLUOaI24LpvQPls1Ru_qECJrENwzD7XImd&index=1)
[^4]: [D2XX Programmer's Guide](https://ftdichip.com/wp-content/uploads/2025/06/D2XX_Programmers_Guide.pdf)