# Week 24
## Monday
No school
## Tuesday
Tried to get hoverboard to spin with normal encoder
In the morning I attached the encoder mount to the hoverboard motor setup. After connecting and encoder and configuring the axis in odrivetool, I attempted to calibrate and run the motor. While I am able to spin the motor, I am still running into problems with the roughness and with incorrect cpr measurements during calibration. 

Taking a break from the hoverboard motor, I decided to work on controlling two odrive boards at once in a python script. Albert was working on this last week, but was out sick today, so I decided to take a shot at it. Noticing that odrivetool allows for connection to two ODrive boards, I decided to look into the source code for odrivetool. This turned out to be fairly complicated, but it did show the parameters in the odrive.find_all() command. I believe this is a good jumping off point for finding a solution, but did not find one today.

In the afternoon I helped the group working on the Conference Sand Table with the ODrive motor controlling their central axis. 

Idea for connecting 2 odrives
Try to calibrate conference sand table
## Wednesday
Almost broke everything but didnt. decided to switch to larger power supply
## Thursday
larger power supply want enough so decided to use the beast. Tested beast on hoverboard with 36 volts. made no difference
## Friday
Set up beast on sand table. made it calibrate. got stuck in some places. found wheel rubbing in some places. spacer was made. much smoother. seems good, but control loop is kind of slow to react. want new transmission

Albert found way to connect to specific odrive after finding which usb address it was connected to. I made a script which automatically finds the address and puts the odrives in a list.
```python
import usb.core
import odrive
dev = usb.core.find(find_all=1, idVendor=0x1209, idProduct=0x0d32)
od = []
try:
    while True:
        a = next(dev)
        od.append(odrive.find_any('usb:%s:%s' % (a.bus, a.address)))
        print('added')
except:
    pass
print(len(od))
```