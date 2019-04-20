![Blue Pill](https://github.com/mackelec/BluePill_stm32Duino_how_I_set_it_up/blob/master/images/STM32_BP_Alt_Top_View2.jpg)



How I setup the Arduino IDE for Roger Clark's stm32Duino Core, flash the HID bootloader and describe the BluePill USB mod.

### Introduction

The "BluePill" stm32F103C8 is a low cost (~USD 2.50), high performance 32 bit module available through aliExpress and ebay.  The manufacture of these module are a little Ordinary, with a persistent assembly error concerning R10.  Unlike the Arduino products like the Nano etc, these take a little setting up - but they are worth it!!

###  Background

This wiki was assembled to help speed up the access to using the Blue Pill.  I am far from being an expert, you'll find those at www.stm32duino.com and https://mcu.selfip.com .  Most material, references and images are sourced these forums.

### note on UPLOAD-ing

While this wiki covers the HID USB method of uploading, I often find that I prefer to stick to the serial method of uploading.  Others may prefer ST-Link also.