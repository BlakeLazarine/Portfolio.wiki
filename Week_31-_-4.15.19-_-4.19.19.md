# Week 31
## Monday
At this point, I cannot work very much on the hoverboard project until manufacturing gets more motor mounts to me. I've already tested the calibration and homing. I spent the morning working with the conference sand table group to troubleshoot an ODrive problem they had been having. Last Friday, after successfully calibrating the central motor, an attempt to rotate the central motor caused Dylan to hear a 'click' and then see that an encoder port on the radial board was fried. After a significant amount of discussion, we came up with the theory that the screws in the central motor may have eaten into the coils. The problem could also be due to improper grounding of the project, possibly through an unwanted connection between the chassis and the encoder body. We investigated the motor in question and found that the screws were, indeed, in too far. While I was not in class, the group replaced the motor and grounded the project in numerous locations.

In the afternoon, I set up an ODrive for use in an upcoming project (I think it is a manual calculator or something to do with binary). This project requires 3 ODrive motors (x, y, z), so I added my method for finding multiple odrives into the ODrive_Ease_Lib
```python
import usb.core
def find_ODrives():
    dev = usb.core.find(find_all=1, idVendor=0x1209, idProduct=0x0d32)
    od = []
    try:
        while True:
            a = next(dev)
            od.append(odrive.find_any('usb:%s:%s' % (a.bus, a.address)))
            print('added')
    except:
        pass
    return od
```

I then set up an ODrive board and connected all the wires to the motors in the current bare-bones setup. For the time being, I am only connecting to the x and y motors, as the power supply board only had holes for 1 ODrive board.
[[images/Wk31/mon.JPG]]
## Tuesday
I started the morning by testing the motion of the motors and found that I was able to connect to and control the motors. Because I got annoyed at needing to run a separate command for each motor (and I figured it would make the mode cleaner) I decided to add cartesian motor functionality to the ease lib.

This is what I have after resolving the syntax errors
```python
class double_ODrive(object):
    
    #ax_X and ax_Y are ODrive_Axis objects
    def __init__(self, ax_X, ax_Y):
        self.y = ax_X
        self.x = ax_Y

    def calibrate(self):
        self.x.axis.requested_state = AXIS_STATE_FULL_CALIBRATION_SEQUENCE
        self.y.axis.requested_state = AXIS_STATE_FULL_CALIBRATION_SEQUENCE
        start = time.time()
        while self.x.axis.current_state != AXIS_STATE_IDLE or self.x.axis.current_state != AXIS_STATE_IDLE:
            time.sleep(0.1)
            if time.time() - start > 15:
                print('could not calibrate, try rebooting odrive')
                return False

    def get_pos(self):
        return [self.x.get_pos, self.y.get_pos()]

    def set_pos(self, pos_x, pos_y):
        self.x.set_pos(pos_x)
        self.y.set_pos(pos_y)

    def home_with_vel(self, vel_x, vel_y):
        self.x.set_vel(vel_x)
        self.y.set_vel(vel_y)
        while(self.x.is_busy() or self.y.is_busy()):
            time.sleep(0.3)

        time.sleep(1)
        self.x.set_zero(self.x.get_raw_pos())
        self.y.set_zero(self.y.get_raw_pos())

        print("done homing")
```
Though this is only basic functionality, it does make using the two-dimensional motor control significantly easier.
I noticed that the motors can take a while to ramp up in velocity, resulting in a homing failure.

In the afternoon, the design team was working on the mechanics of the project I have been working on, so instead of programming, I just drilled holes into the power board for a second ODrive board. Because I was using a very rough system (basically eyesight and pencil marks), this process included a few misplaced holes but I eventually got there.
## Wednesday
Today I worked on testing the cartesian motor system I have been working. To resolve the ramp-up speed problem, I just raised the vel gain values for the two motors. Even after doing this, I was still having problems with homing. I realized that, because I do not have a delay between setting the speed and checking if it is still moving, the motor has 0 time to raise its speed and therefore could not home correctly. I simply added a 1 second delay here and the issue was resolved. I then got to testing the effectiveness of my other cartesian motor methods. I found that the box is around 150000 encoder ticks in each direction, but getting an exact number is not possible until the proximity sensors are connected. Mr. Harlow says that the board to do this is arriving later today, so tomorrow I will get to that.
## Thursday
Today I focussed on making the boards and wires I need for the project. One of the circuit boards came with holes that are too small. I tried to use a drill press to enlarge these, but often times the metal ring came up, so using the board would be more trouble that it would be worth. Luckily, 1 board mostly survived, so the circuit can be tested on that and we can order more. I also worked on soldering the wires I need to power the vertical motor and on the 3-pin connector for the proximity sensors. I was given a board which includes the chip that scales the signal voltage for the proximity sensor down to a level usable by the ODrive. Unfortunately, when I tested the board, there was a small fire as soon as I applied power. Mr. Harlow and I discovered that the schematic designed for the board had treated the chip as if it were vertically inverted, causing the vcc and gnd to be in the reverse spots. Luckily, the board was not connected to an ODrive, so the damage was not too great.
## Friday
Much of my time in the morning was spent preparing hoverboard motor shells for being drilled. Jasmine from manufacturing is drilling the holes for mounting and cooling. Also, Theo and Taylor have been working on the mounting blocks that attach to the front of the hoverboard motors. I mostly spent the morning taking apart hoverboard motors and separating their parts. When I gave Jasmine the first fresh motor, she found that the shell was slightly smaller than the other ones we had used. This is further evidence of the hoverboard motors having very little standardization. Luckily, we had other motors that are the right size and I was able to give her the shells to work on in the afternoon.

[[images/Wk31/fri.JPG]]

In the morning I also tested using the vertical motor, which worked very smoothly but could possibly use an increase in vel_gain. I am reminded that because the screws being used are too long, I needed to place a washer underneath the screwhead to keep the system rigid, which is important in using the ODrive motors.

In the afternoon, the design team was working on adding the power chain to the project I have been working on, so I started standardizing the code. I created a Moving-Mosaic Github repository and put in the code I have created for initialization.
```python
import odrive
from ODrive_Ease_Lib import *
horiz_serial = 35623325151307
vert_serial = 35790827040843
od = ODrive_Ease_Lib.find_ODrives()
h = None
v = None
if od[0].serial_number == horiz_serial:
    h = od[0]
    v = od[1]
else:
    h = od[1]
    v = od[0]
x = ODrive_Axis(h.axis1)
y = ODrive_Axis(h.axis0)
a = double_ODrive(x,y)
x.set_vel_gain(0.0017)
y.set_vel_gain(0.0011)
x.axis.controller.config.vel_limit_tolerance = 0
y.axis.controller.config.vel_limit_tolerance = 0
z = ODrive_Axis(v.axis1)

a.calibrate()
x.axis.max_endstop.config.gpio_num = 2
y.axis.max_endstop.config.gpio_num = 3
z.axis.max_endstop.config.gpio_num = 4
a.home_with_endstops(5000,5000)
```

I also added a function to the double-axis ODrive object for homing both x and y with endstops simultaneously. The code is basically the same as the method I made for homing a single motor in this way, but activates two axes at once.
```python
#only use with Wetmelon's endstop firmware
def home_with_endstops(self, vel_x, vel_y):
    self.x.axis.min_endstop.config.enabled = True
    self.x.axis.max_endstop.config.enabled = True
    self.y.axis.min_endstop.confid.enabled = True
    self.y.axis.max_endstop.config.enabled = True
    self.x.set_vel(vel_x)
    self.y.set_vel(vel_y)
    while(self.x.axis.error == 0 or self.y.axis.error == 0):
        pass
    if self.x.axis.error == 0x800 or self.x.axis.error == 0x1000:
        self.x.set_zero(self.x.get_raw_pos())
        self.x.axis.error = 0
    
    if self.y.axis.error == 0x800 or self.y.axis.error == 0x1000:
        self.y.set_zero(self.y.get_raw_pos())
        self.y.axis.error = 0
    self.x.axis.min_endstop.config.enabled = False
    self.x.axis.max_endstop.config.enabled = False
    self.y.axis.min_endstop.confid.enabled = False
    self.y.axis.max_endstop.config.enabled = False
```