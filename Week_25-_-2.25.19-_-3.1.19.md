# Week 25
## Monday
I started the day working with Dylan to isolate a problem his group was having with radial motors for the sand table. One of the two motors was not completing its calibration. We were trying to determine if the source of the problem lies in the encoder or in the ODrive. After tracking the problem through a number of iterations it seems most likely that there is a problem with encoder port 1 on the ODrive board. Some searching on the ODrive forum showed the possibility of there being a corruption with the firmware. When we went to flash a fresh copy of the firmware, we ran into an error, but each time we tried the error was different. When I came back during 6th period, the ODrive was not even discoverable as a USB device. Luckily, Mr. Harlow had ordered an ST link expecting an event like this to occur at some point. Dylan and I looked at the ODrive tutorial for using the ST link and were able to successfully flash a new firmware. Fortunately, the board was able to connect and control motors, but unfortunately sensor port 1 was still not working.

I decided to test out the second hoverboard motor bought by the DPEA to see if the problems we had been having were caused by the motor rather than software. Though I only ran it for a few seconds in sensorless mode, there was no clunk! This is very good and I will continue working on using this motor.
## Tuesday
Now that I have a working hoverboard motor, I switched out the rubber encasing that was on it with the encoder mount encasing from the first motor. After doing this I tested running the hoverboard motor with closed loop control from the encoder. This worked really well! The only problem was that Mr. Harlow and I noticed the end shaft is slightly bent, likely due to being dropped or something of that nature. We brought the hoverboard setup to the machine shop and began re-centering it with a lathe once again. Now that the motor spins more smoothly, the finish on the cut is much nicer.
## Wednesday
In the morning, the first thing I did was finish up lathing the encoder shaft down to 5 mm. When doing this, I noticed that the hoverboard motor can get very very hot
Finished re-lathing the cover
tested again, its all good!
Made system which turns the motor 90 degrees then switched direction
## Thursday
Paul showed me problem with his system - I fixde it
worked with Dylan to resolve OVERSPEED error
set od.axis1.controller.vel_limit_tolerance to 0 to fix this error.
Made motion tester more consistent
attached arm to hoverboard motor to find its strength
## Friday
looked into making encoder calibration not move the motor so much. found that it was not moving smoothly. Isolated problem to motor direction variable. now it works, but has to calibrate in a certain direction. Tried to run old motor but there was a motor error and would not even do motor calibration. We will never know for sure if this was the cause or not