# Week 28
## Monday
My work with the hoverboard motor is on pause until the improved encoder holder is completed, so I spent the morning performing odd jobs and helping people with their projects. I worked with Albert to try to isolate the cause of the jittering in the Gantry Game. His code had worked perfectly when running it from his laptop, but when trying to run it from a Raspberry Pi, it had the jittering problem. We think this is caused by the Pi not having enough processing power to keep up with the motion of the axes. Last week I suggested he use an open-loop back up option in situations where the calculations were taking too long. Today he added something similar where he planned out the entire trajectory before telling the arms to move.

I also helped Leo finalize and test his electronics. We used a circuit diagram to check if the connections for using and charging the batteries. When checking these connections with a multimeter, we found one instance where a relay was connected to the wrong part of the project and was able to quickly fix this.

In the afternoon I started looking into ODrive custom firmware development. There was a community post which claimed that someone had made a branch of the ODrive firmware which implemented using GPIO pins (such as for a limit switch). This branch does not have a compiled version, so I need to look into converting firmware code into a usable format. The ODrive documentation gives a way of doing this, but I ran into trouble when installing the required packages. The problems I encountered, however, give seemingly-useful error messages which should hopefully allow me to resolve the issue quickly. I also tried looking into the firmware code to see how I could use a limit switch but was not able to find anything useful in the amount of time I spent on it.
## Tuesday
## Wednesday
## Thursday
## Friday