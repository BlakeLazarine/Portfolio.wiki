# Week 24
## Monday
No school
## Tuesday
Tried to get hoverboard to spin with normal encoder
In the morning I attached the encoder mount to the hoverboard motor setup. After connecting and encoder and configuring the axis in odrivetool, I attempted to calibrate and run the motor. While I am able to spin the motor, I am still running into problems with the roughness and with incorrect cpr measurements during calibration. 

Taking a break from the hoverboard motor, I decided to work on controlling two odrive boards at once in a python script. Albert was working on this last week, but was out sick today, so I decided to take a shot at it. Noticing that odrivetool allows for connection to two ODrive boards, I decided to look into the source code for odrivetool. This turned out to be fairly complicated, but it did show the parameters in the odrive.find_all() command. I believe this is a good jumping off point for finding a solution, but did not find one today.

In the afternoon I helped the group working on the Conference Sand Table with the ODrive motor controlling their central axis. It seemed as though the motor was not receiving enough current to properly move the arm, causing calibration to fail. When I increased the calibration current, it seemed as though too much was drawn from the power supply, causing a temporary drop in power. It seems as though this power supply is too small to handle the loads we need for this motor. Interestingly, after we dropped the power once, it became super easy to do so again. We are hoping that we did not permanently damage the power supply.

## Wednesday
In attempt to use a larger power supply, we decided the easiest thing to do was to have the central ODrive board connected to its own power supply. Because I did not believe danger could be transmitted over USB cable, I did not think to connect the grounds of the two power supplies. I figured that since I do not need to connect the pi to the same ground as the ODrive when plugging into the wall, I would not need to do so here. I was wrong. We created a small fire on the circuit board above the pi (Pi hat) and were afraid we broke everything in the project, including up to 3 ODrives. Luckily, our testing revealed that the only damage was to the Pi, Pi hat, and a fuse. We did not test the two basic motor controllers, so those still may be damaged.

While I was not in engineering, Dylan switched the whole project over to the larger power supply.
## Thursday
Using the larger power supply, we still ran into the problems we were before, though at a higher threshold. That being said, we were able to successfully calibrate the motor once and use it to spin the arm around. We decided to use a different power supply which is absolutely massive. This power supply has the ability to set the voltage. Mr. Harlow had noted that the hoverboard motors generally run on 36 volts, while we had been running them with 24. We tested out the new power supply on only the hoverboard motor, but got no change in results.

## Friday
Today Dylan and I moved the large power supply over to the sand table. With the additional power of this supply, successful calibration was consistent. We noticed that the arm had more trouble moving in some areas than others. At first, we thought this was just caused by an unevenness in the table (which there was some amount of), but Dylan discovered that when the arm moves in a certain direction at certain points in its rotation, the end wheel rubs against the metal block to which it is attached. This causes some friction which slows down the motion, giving the irregular patterns we had observed. A spacer got made to stop the friction and this problem was solved. The arm now spins smoothly! The only issue is that the control loop seems fairly slow to respond. This may be solvable by changing gain values, but I think a better solution is to increase the ratio on the transmission.

Albert found way to connect to specific odrive after finding which usb address it was connected to. I made a script which automatically finds the address and puts the odrives in a list.
```python
import usb.core
import odrive
dev = usb.core.find(find_all=1, idVendor=0x1209, idProduct=0x0d32) # id numbers are specific to ODrive boards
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