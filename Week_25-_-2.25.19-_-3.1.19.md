# Week 25
## Monday
Tried new hoverboard motor
ODrive board was maybe not working - tried to isolate problem. Reflashed firmware. wasnt working. used ST link
## Tuesday
Put on old cover and encoder - put in lathe 
## Wednesday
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