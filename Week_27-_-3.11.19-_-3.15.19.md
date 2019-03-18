# Week 27
## Monday
In the morning, Paul and I investigated the connection issues from last Friday. We tried using a second surface tablet and it was still giving the errors. We believed the problem was with the USB connection between the ODrive and the surface. We tried replacing the USB cable but this did not yield any results. I do not remember what caused us to have this next idea, but Paul and I both wanted to try connecting the ODrive directly to the surface without going through the USB hub. This worked! We stopped having connectivity issues. We tried using different types of USB hubs and the connection was stable with these as well. It seems the USB hub was the problem. I am not sure why this is the case since these hubs work with other ODrive setups. But everything is working now without error, so I think we are just going to keep going.

We noticed that the disc could not spin at a constant velocity. We thought that by increasing the gain values, the controller would be able to remedy this. We used the recommended tuning method of slowly increasing the velocity gain until the motor began vibrating, then half-ing it. This did not solve our problem. 

Dylan found that the reason the ODrive boards were having trouble was that one of the encoders was faulty, creating a short which was breaking the signal ports.

In the afternoon, I started helping Albert get setup with using the Raspberry Pi. I helped him configure his laptop to ssh into the Pi. This was slightly problematic, though, since it seems that Linux systems can only connect to one network at any time. Because of this, Albert cannot use the internet while ssh-ing into his RPi. 

## Tuesday
In the morning, Paul and I figured out that the inconsistencies in the motion were caused by a lopsidedness in the disc. We figured that the bottom point when the disc stabilized would be the heaviest part of the disc. We then put that part on the horizontal and measured the downward force on it with a spring scale. We found that the force was equal to that applied by 150 g at Earth's surface. We used 150g of broken drill bits (because they are made from tungsten which is very dense) as a counterweight on the opposite end of the disc. We taped the counterweight on and the imbalance was resolved. The disc now rotates with constant speed.

I had an incident with the hoverboard motor where it swung out of control in one direction then switched and swung out of control in the other direction. I noticed that the encoder was popping out of its holder, so I think that the cause was in the encoder not sending any signal. I replaced the encoder holder and taped it down. This seems to have resolved the problem.

In the afternoon, I helped Albert get setup with controlling steppers with the Slush Engine. We started by wiring up the stepper for the pen gripper. We heard the whine of the motor but did not know what to look for in terms of physical motion.
## Wednesday

At the end of last year, the vertical motion stepper for the pen of the gantry game was removed from its gearbox, which was left on the project. We had to find an adequate replacement (has correct size gear on the motor shaft) and install it in the project. At first, we could hear the whine of the motor, but could not see any motion. We eventually found a solution and were able to spin the motor quickly enough to see real results.

With the Tilter Maze now functional, we were able to run full run-throughs and adjust speed and sensitivity for the best user experience.

## Thursday

Today I ran more testing with the hoverboard motor. I got to the point where it seemed just using the position controller was sufficient for a stable system without oscillation. But when I saved the configuration and rebooted the system, the oscillation returned. I have not been able to isolate the causes of this inconsistency, but I have noticed the flimsy-ness of the encoder holder and have a hunch that this may be the root cause.

In the afternoon it acted up and broke the whole setup (one screw broke in the holder like the one did last week and the other was flung out. It seems like the threading of the screw holes is partially damaged, which may cause some of the instability). Think the problem has to do with the encoder being jostled by the motor, making the encoder not send any signal, so motor swings out of control. Saw shaft was bent, took it to the machine shop, but no lathes were available. 

I noticed that the shaft was bent. I mostly remedied this by use of a hammer but will need to put it into the lathe to completely resolve the problem. Unfortunately, the machine shop was completely full today, so I will try again tomorrow during 6th period.
[[images/Wk27.JPG]]
## Friday
The day started with a presentation on the Maker Fair trip this May. This put into perspective just how little time is left to get everything done before Maker Fair. Especially with the hoverboard motor, I am going to need to work quickly to finish my tests and troubleshooting with enough time for the motors to be implemented in the delta arm.

While waiting for the machine shop to clear up, I tested the 3 ODrive boards we suspected of being at least partially broken. There were 2 which we think had the faulty encoder fry one of their sensor ports and one which we believed was completely busted. For the first board, it seems we were correct, and only one port was functional. Luckily, there are a number of projects with an odd number of ODrive motors, so this board can still be used. We also found that the one we suspected of being completely busted was as such. I tried reflashing the firmware with the ST-Link, as it was not detected as a USB device. This, unfortunately, did not work. The last board had soldered ends on it, including for the power input. It required a connector which we currently use for the large batteries. We did not have a wire which connected two batteries in series and output the power with this connector so I made one by connecting existing wires. Because batteries connected in series are connected by their opposite poles, I made the mistake of having the connector use opposite polarity from what it should be. This caused there to be a spark and smoke the instant I touched the connector. Luckily I was able to remove the wire before any fire appeared, but I do not think there is any hope for this board.

Paul found that raising the encoder bandwidth can allow for using a higher velocity gain value. We doubled this value for the tilter maze and then followed the tuning mechanism once again. We were about to increase the velocity gain by about a factor of 2.

In the afternoon I was able to lathe down the encoder shaft for the hoverboard motor from the 5 mm size down to 4 mm. I tested on Mr. Harlow's encoder tester and it seems the hoverboard motor encoder was not damaged by anything it had endured under my testing.