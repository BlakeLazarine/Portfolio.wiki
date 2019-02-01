# Week 20
## Monday
No school
## Tuesday
Molly and I spent this morning making cuts in the AstroTurf. We started by cutting flaps in the center hole. Once doing this, we became able to better identify the indents for the controllers and metal plate. We made internal cuts in these locations and then used a thin alignment tool to poke holes in the AstroTurf as entrance points for the screws which hold down various components. We used a hot glue gun to hold down the edges of the turf around the central cutout. We wanted to remove the rust marks from the metal plate, so we used the sand-blaster behind the machine shop. This worked very well and the plate looks good as new. We screwed down all the surface top additions to the AstroTurf. In the afternoon, I used a heat gun to remove the stray pieces of turf from the edges.
## Wednesday
Today Molly and I worked on installing the new piece of rubber. We ran into some difficulty with this since the holes on the disk which holds down the rubber around the blower did not align with the screw holes. Molly went to machine shop to enlarge these while I finished attaching the rubber. We received the new blower pipe and once Molly got back with the disk 
acquired new blower tube. Nathan had the idea of bending wire to use as a grate between the pipe and the internal fan. 
added grate to blower. We had to get another disk to put the wire between. While this was being done, I worked on testing the software side.

I made the program run on startup of the Pi. Not long after doing this, there was a moment where the blower slammed into each side. After this happened I saw that the lead screw was not fully engaged in the encoder. I fixed this problem and continued testing. I found that sometimes (1/3 attempts), the project would not finish calibration. My experience with broken encoders has always had them not work at all. Because of this I figured the problem had something to do with the run on startup. I figured that if I rebooted the ODrive right when the program ran, the problem would be solved. I implemented this into the code and also added a key combination on the joystick that rebooted the ODrive in case this did not work. This treated the symptoms rather than the cause but I figured it was good enough.

Once the second disk was ready, we used caulking to adhere the pieces together with the grate. and left it to dry overnight.

## Thursday
dropped old tube into project.
group effort to extract
put in new blower tube
to Moxi!
put project on moxi wifi
did setup process
Brandon Science night
## Friday
Was at Moxi to talk to press
made it sleep after 3 minutes
There was a problem with the project later
seemed like encoder trouble so I brought 2 spares
Did some more checks at Moxi
Replaced encoder
Ran more tests
problem solved!
decreased velocity gain values from 0.0005 to 0.0003. This made it move less abruptly, reducing strain
put exhibit back on display
based on mixpanel activity, everything seems to be fine!