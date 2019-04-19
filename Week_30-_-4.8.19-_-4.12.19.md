# Week 30
## Monday
I spent most of my time this day working on installing the plates I cut last week on the tilter maze. Some of the holes on the plate which mounts to the disc did not perfectly line up, so I used a circular file to extend the holes. Also, when I designed the plate that holds the sensor, I planned to thread the holder. However, today I realized that the best way to hold the sensor in place is through the use of 2 nuts and crowns. I then used a drill to enlarge the cut to a clearance hole. 

Paul also pointed out to me that it would be better to have the sensor holder mounted at 2 points rather than just at one, even though the friction is large enough where it requires a large amount of force to move. Additionally, the position of the sensor is slightly too low to pick up the screw. I was able to use a washer for detection, but it would be better to alter the piece.

In the afternoon, I tightened the screw holding the sensor holder too much and the acrylic broke. This only made me more committed to remaking the plate, but with a few modifications this time.
[[images/Wk30/mon.PNG]]
## Tuesday
In the morning I worked mostly on the hoverboard motor setup. First, I soldered wires onto a limit switch and plugged them into the ODrive GPIO pins. At first, I tried connecting them to high voltage and input, but this did not have the state changing when the switch was pressed. I found that the connection needs to be made between ground and the input in order for a signal to be sent. Once I set the switch up, I started working on the programming. I had to set the vel_limit_tolerance to 0 to prevent a control error, but other than that everything worked very well. The homing with the endstop went well and I could control it smoothly. Next step is to use encoder index for calibration rather than a full offset calibration.

In the afternoon I laser cut the second version of the proximity sensor holder. I ran into a few problems as this was the first time I used the laser cutter on my own, but was ultimately successful. I then installed the plate and sensor into the Tilter Maze and tested. Everything worked! The sensor was detecting the screw and sending data.

I then helped Taylor in moving the hoverboard motor mounts to the other side of the plate, as the plate is not symmetrical and the parts were initially put on the wrong side.
[[images/Wk30/tues.JPG]]
## Wednesday
I started the day by replacing the graphics card in Donna's computer. This was a pretty straightforward process, but I did need to update the video driver.

I then spoke with Paul about the direction of the tilter maze. He is working on a custom version of the code which implements receiving sensor data from GPIO pins without going through the restrictions of Wetmelon's endstop branch. He says he is almost done with it, and now that the sensor is in place things should move pretty quickly.

I worked with the Conference Sand Table group to troubleshoot some problems they have been having. Even though this was not happening at the start of the day, the power supply was not able to keep up when the central motor ODrive was told to run motor calibration. We ran a number of tests to isolate the problem, and it seems the problem follows the motor. We hypothesize that a screw went too far into the motor and damaged some of the coils. Interestingly, we have had no problems while using the large external power supply. For the time being, we will use this supply until we are certain about the source of the problem and have a permanent solution to it.
## Thursday
On Thursday morning, I worked on using index searching for hoverboard motor calibration. I found that I can use this system before homing so that I would not have to have the motor spin a whole 180 degrees in calibration. This is very important as having all three arms move that much could lead to calibration failures or collisions. My tests were all successful. I had to reverse the index search speed from positive 10 to negative 10. There is also a common problem with ODrive where a controller error is given unless the axis.controller.config.vel_limit_tolerance is set to 0

In the afternoon I unpackaged and disassembled another hoverboard motor. Interestingly, this motor required much more force to take apart than the previous ones had been. The rubber on the outside was thicker, the screws were put in tighter, and the magnetic force holding the parts of the motor together were stronger. I was ultimately able to take it apart, but this does show that the hoverboards are not perfectly standardized. Hopefully, this will not be a problem, since I would be operating all of them in a controlled manner.
## Friday
I was not at school on Friday