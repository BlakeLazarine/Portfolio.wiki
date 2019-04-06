# Week 29
## Monday
Today was the first day back from Spring Break, so I started the day by getting re-acquainted with where I was when I was last in the DPEA. I ran another test with the endstops and it still worked. Today I worked on creating a script which made homing with these systems easy. I found that attempting to move the motor while the switch is pressed simply resets the error preventing the motor from moving. I had to include in my function a system which enables the switches while homing and disables them afterward.
```python
def home_with_endstop(ax, direction=1, speed=5000):
    ax.axis.min_endstop.config.enabled = True
    ax.axis.max_endstop.config.enabled = True
    ax.set_vel(direction * speed)
    while(ax.axis.error == 0):
        pass
    if ax.axis.error == 2048:
        ax.set_zero(ax.get_raw_pos())
        ax.axis.error = 0
    ax.axis.min_endstop.config.enabled = False
    ax.axis.max_endstop.config.enabled = False
```
I helped Albert a little bit today with the Gantry Game. He was telling me that the limiting factor with running his program from a pi is in the set_pos() function, which he calls repeatedly. I remembered from when I wrote the set_pos() method that the method sets the control mode with each call, which can take a considerable amount of time. I recommended that he stop using set_pos() and start directly setting the value of the position setpoint. It seems this helped speed things up quite a bit.

In the afternoon I started working on building a circuit board which takes the 24v output from the proximity sensors and scales it down to a voltage useable by ODrive. Molly had shown me the instrumental chip before, so I really just need to assemble and test.
## Tuesday
Today I worked on the proximity sensor scaler. This involved quite a bit of soldering connector pins into a breadboard and using a wire wrapping tool to connect various points.
In 6th period I finished assembling and started to test. First, I tested separate from an ODrive, not wanting to risk breaking one. I found that when the sensor detected metal, the output cable would read 0.7v and when it did not it would read 5v (it could be 3.3v but I was using a 5v reference). The 0.7v low voltage is expected, but somewhat worrying because when 0.8v is reached the signal is not considered low. This has not amounted to anything in previous projects, but it is still something to consider. I then tested the setup on an ODrive board and tested using the sensor as an endstop. This worked very well! Tomorrow I will be attaching the board to the tilter maze to use as its homing mechanism.
[[images/Week29/tues1.JPG]]
[[images/Week29/tues2.JPG]]
## Wednesday
I spent the first half of my time in the DPEA today cleaning up my workstation. I had quite a bit of spare parts and loose screws around the desk I work at, which now is mostly put away.

After this, I made the system for attaching the voltage converter board onto the tilter maze. I wanted to do this well, so I used calipers and a high-precision ruler to make markings in chosen points before drilling and tapping.
## Thursday
I started the day by finalizing the circuit I was installing yesterday which scaled down the signal voltage from a proximity sensor on the tilter maze. The next step is to create mounts for the sensor and the object it senses. The best way to design these is with solidworks, so I began installing the program onto my laptop.

Since I was last in the DPEA, Taylor had finished manufacturing the mounting plate for the hoverboard motors and has delivered it to me for programming. Today I installed the motor into the mounts and resumed programming. My tests seemed to go well. Once I got the vel gain right (0.001), the motion was very smooth and well-controlled. Once the endstop is installed on the plate, I will start the actual programming of the device to control the motors how we so desire.

In the afternoon I discussed with Mr. Harlow the direction we want to go with the proximity sensor. The large disc is going to have an attached acrylic plate which sticks out a little bit and holds a screw just above a proximity sensor. I then began CAD-ing a design for this.
## Friday
I spent most of the morning CAD-ing the two plates I am designing for the tilter maze. It has been quite a while since I last used Solidworks so I was a little bit rusty, but I was able to pick it up quickly enough.

In the afternoon, Dylan showed me the new transmission for the conference sand table. This new transmission has a 600:1 ratio, so it is able to move in a very controlled manner. At first, we were having some connection issues, but this was only when we were connecting to Dylan's surface which runs windows. Once I tried using my linux tablet, the problems all went away. The motor is just barely able to spin fast enough for the arm to rotate at the speed we want. This means that there is very little load on the motor while it is accelerating/decelerating. We will need to be mindful of not spinning the arm manually from the tabletop, as the transmission may make the motor spin far faster than would be good for the circuit. 

[[images/Week29/screwbracket.PNG]]
[[images/Week29/proxhold.PNG]]

Nathan helped me take my CAD models to the laser cutter and have them cut into a piece of 1/8" acrylic. This worked well, on Monday I will install the plate into my project and hope my measurements were correct.