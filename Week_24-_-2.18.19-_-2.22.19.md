# Week 24
## Monday
No school
## Tuesday
Tried to get hoverboard to spin with normal encoder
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