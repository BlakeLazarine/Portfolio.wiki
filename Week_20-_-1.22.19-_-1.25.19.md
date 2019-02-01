# Week 20
## Monday
No school
## Tuesday
Molly and I spent this morning making cuts in the AstroTurf. We started by cutting flaps in the center hole. 

[[images/Week20/Tues-1.jpg]]

Once doing this, we became able to better identify the indents for the controllers and metal plate. We made internal cuts in these locations and then used a thin alignment tool to poke holes in the AstroTurf as entrance points for the screws which hold down various components. We used a hot glue gun to hold down the edges of the turf around the central cutout. We wanted to remove the rust marks from the metal plate, so we used the sand-blaster behind the machine shop. This worked very well and the plate looks good as new. We screwed down all the surface top additions to the AstroTurf. In the afternoon, I used a heat gun to remove the stray pieces of turf from the edges.
[[images/Week20/Tues-2.jpg]]
## Wednesday
Today Molly and I worked on installing the new piece of rubber. We ran into some difficulty with this since the holes on the disk which holds down the rubber around the blower did not align with the screw holes. Molly went to machine shop to enlarge these while I finished attaching the rubber. We received the new blower pipe and once Molly got back with the disk 
acquired new blower tube. Nathan had the idea of bending wire to use as a grate between the pipe and the internal fan. 
added grate to blower. We had to get another disk to put the wire between. While this was being done, I worked on testing the software side.

I made the program run on startup of the Pi. Not long after doing this, there was a moment where the blower slammed into each side. After this happened I saw that the lead screw was not fully engaged in the encoder. I fixed this problem and continued testing. I found that sometimes (1/3 attempts), the project would not finish calibration. My experience with broken encoders has always had them not work at all. Because of this I figured the problem had something to do with the run on startup. I figured that if I rebooted the ODrive right when the program ran, the problem would be solved. I implemented this into the code and also added a key combination on the joystick that rebooted the ODrive in case this did not work. This treated the symptoms rather than the cause but I figured it was good enough.

Once the second disk was ready, we used caulking to adhere the pieces together with the grate. and left it to dry overnight.

## Thursday
Today is the day the Bernoulli is being sent to Moxi, so I spent the morning making finishing touches. Before we were able to install the new pipe, we accidentally dropped the old one inside the blower. Luckily, the fan was off, but this was bad nonetheless. It is rather difficult to extract things from the inside of the blower and this quickly became a group endeavor. We first tried using a magnetic stick but that did not work. Our last idea was to use two long pieces of metal as chopsticks. To make this easier, we added tape to the ends which increased traction between the sticks and the pipe. This was ultimately successful. As soon as this was complete, we attached the new blower pipe.
[[images/Week20/Thurs-1.jpg]]
We ran some testing to see if the calibration problem was still there. Unfortunately it was, but using the 3-button reboot combination worked every time I tested it. This was not a great solution, but it seemed like the only option we really had at that point.

At the last moment, it seems the project power switch spontaneously broke on us. Molly, Mr. Harlow, and I spent about 15 minutes replacing the old switch with a new one.

The project was sent off to Moxi! In the afternoon I went with Nathan to Moxi to get the projects set up. I only worked with the Bernoulli: got it connected to the Moxi Wifi, cleaned up the dust from both the inside and outside, and ran more testing. While at Moxi, I ran into no problems with the calibration.

[[images/Week20/Thurs-2.jpg]]

Afterwards, I went to the Brandon Elementary School Science Night to represent the DPEA. We took with us the Spin-o-graph, Music Machine, and Ball Wall projects and I helped present the first two. We found that kids were all really excited to use these projects, which was especially good for the Music Machine since this was the first time we did field testing with it as it is still in the prototype stage.
## Friday
In the morning I went to Moxi for the launch of the DPEA exhibits. I spoke with a few journalists covering the story about the Bernoulli project and my role in it. While here, I made a quick change to have the project sleep after 3 minutes rather than 30 seconds.

Shortly after returning to DP, I received news that the horizontal motion was having difficulties. I saw a video of it malfunctioning and came to the conclusion that the problem most likely lies with the encoder. It seems the encoder works about 1/2 of the time, which is somewhat strange as usually broken encoders plainly work none of the time. In the afternoon I went on my own to Moxi with a set of tools and 2 spare encoders to investigate and resolve the problem. Once getting there, the tests I ran made it seem more and more like an encoder problem. This would also explain the calibration issue which started on Wednesday. I replaced the encoder on the end and ran more tests. Everything seems to have been resolved. I think the problem originated with that slamming of the blower to both ends. With the internals of the project now being in a more controlled environment, it seems fairly unlikely that this problem re-occurs.

In order to reduce strain on the internals, I reduced the acceleration of the horizontal motion. This turned out to be a relatively simple process, I just had to change the velocity gain value from 0.0005 to 0.0003 in the control loop run by the ODrive.

I took the project back to the DPEA exhibition and it seems to be working perfectly. Since then, I have looked at the Bernoulli's Mixpanel activity, everything seems to be fine!
[[images/Week20/Fri-1.jpg]]
[[images/Week20/Fri-2.jpg]]