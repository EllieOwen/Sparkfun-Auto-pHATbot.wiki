This is the chassis I'm starting with.  The gear motors have encoders.
<img title=" DIY Smart RC Robot Car Self-balancing Car APP Control Compitable With Arduino" alt="" class="swiper-lazy swiper-lazy-loaded" src="https://img.staticbg.com/thumb/large/oaupload/banggood/images/FD/41/b2b40ecb-4d1a-46e1-8bbf-5d68e0ad5179.jpg.webp">
Description:
* Product: Self-balancing RC Robot Car
* Materials: Metal+Acrylic+Electronic Components
* Battery: 11.1V 1900mAh Lipo Batteries(included)
* Charger: B3 10W Smart Battery Charger
* Clamping Angle: 18°(max)
* Motor: 7-12V
* Power: 4.32W
* Stall Current: 2.8A
* Stall Torque: 10kgf.cm
* Rated Current: 360mA
* Rated Torque: 1.0kgf.cm
* No-load Speed: 330rpm
* Reduction Ratio: 1:30
* Output Shaft: 6mm


<img src="https://img.staticbg.com/images/oaupload/banggood/images/6F/9C/a6dd138c-95de-488b-9e02-5d2c7128b22e.jpg" alt=" DIY Smart RC Robot Car Self-balancing Car APP Control Compitable With Arduino" title=" DIY Smart RC Robot Car Self-balancing Car APP Control Compitable With Arduino">

This robot balances on its own but the instructions were all in Chinese and I never found any in English.  It also did not utilize the encoders on the gearmotors.  So I'll need to figure out how to program this myself and should use something more powerful than the Arduino.

My current plan is to remove the Arduino Clone and adding the [Sparkfun Auto pHAT](https://www.sparkfun.com/products/16328) and Raspberry Pi to it.

![Sparkfun Auto pHAT](https://cdn.sparkfun.com//assets/parts/1/5/0/3/5/16328-SparkFun_Auto_pHAT_for_Raspberry_Pi-01b.jpg)  
This is the Hookup Guide from Sparkfun.  https://learn.sparkfun.com/tutorials/sparkfun-auto-phat-hookup-guide

I can initially use a Raspberry Pi to control the robot but I also have a Jetson Nano that could add more computing power for AI and Machine Vision experiments.

This robot will have a lot of similarities with NVIDIA's [Jetbot](https://github.com/NVIDIA-AI-IOT/jetbot/wiki).
![NVIDIA's Jetbot](https://github.com/NVIDIA-AI-IOT/jetbot/wiki/images/jetson-jetbot-illustration_1600x1260.png)