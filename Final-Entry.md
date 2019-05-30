My main thing this year was learning the ins and outs of the ODrive motor controller. I kept on learning about new features and troubleshooting techniques as I implemented the ODrive into more and more projects and did investigation outside of any particular project. My crowning achievement is in the ODrive_Ease_Lib I have made. At first, this was just a means of repeating basic functions in a more streamlined fashion but has expanded to include functionality which greatly improves the use of ODrive(s) in our projects.

## Guitar
The very first project to receive ODrive support was the Guitar. Last year the GUitar's abilities were... lacking... to say the least. But now that it has ODrive in it, the Guitar can play a wide variety of songs. My role was in installing the motor and motor controller, identifying causes of failure and other less-than-ideal characteristics, and implementing the usage code into the project. I had to make a few mechanical changes to the project, but my work was mostly on the electrical side of things. The most interesting part of my work was dealing with the noise sent to the amplifier by the ODrive. The current involved in powering the three-phase motor was being picked up by the metal at the surface of the project. This was inducing an effect in the receiver which was sent to the amplifier, producing a loud and high-pitch noise. Once discovering this with the help of mentors, I resolved the problem first by creating a universal ground between all the electronics. To do this with the amplifier, I had to use plugs which briefly split the power cable so that I can connect an additional grounding wire. I then connected alligator grounding clips to various points on the metal frame to find which locations are do most to minimize the unwanted sound. I found that what worked best was a wire going directly from beneath the motor down to the ground. Once properly installing a wire here, the problem was largely irrelevant.

## Bernoulli
Ther Bernoulli, like the Guitar, is an inherited project limited by the weakness of stepper motors. I worked with Molly to replace the motor driving system and completely reorganize the electronics for the project. Once the ODrive was installed, I decided to write the code for the project almost from scratch. The only thing I kept was the fan-controlling code for the arduino. I coded the start sequence and all the troubleshooting that came with it. Further, I included 2 safety systems: a software limit to travel to prevent finger jamming and the cutting of current to the motor if there is too large of resistance for too long. After most of the software and electrical changes had been done, I worked on renovating the surface of the project. I received the project as a barren piece of simple wood. By the time it went to MOXI, though, the project had a green astroturf carpeting with a wooden frame on the top. In January, the Bernoulli began a 3-month lease to MOXI. When it was first sent off, it had a few issues, but I was able to resolve these after not too long.

[[images/Week20/Thurs-2.jpg]]

## Hoverboard Motors


## Moving Mosaic


## Kinetic Maze, Gantry Game, Conference Sand Table