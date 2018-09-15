# Blake Lazarine Portfolio Week 4
## Monday
Today I just about completed building the boards used in the Training Modules. In the afternoon, I worked with Leo Glikbarg to understand and fix the code for the Slush Engine. It seems the developers forgot to include a case for using the B pins. The documentation for the system was poor, so we had to parse through the code and try to make sense of it. We were not able to finish by the end of the day, but did have a lead to follow.
[[images/AnalyzingSlush_9-11-18.jpg]]
This image is from Tuesday but it is the same setup as was used on Monday
## Tuesday
I worked with a group of people to plug in all of the connectors to the Perpetual Motion module.
I continued working on the Slush Engine code. As suspected, the issue lied in the original developers forgetting to include for the case of using the B pins.
In the original Board.py file, the setIOState method was as follows:

```python
def setIOState(self, port, pinNumber, state):
    if port ==0:
        self.bus.write_byte_data(0x20, 0x00, 0x00)

        current = self.bus.read_byte_data(0x20, 0x12)
        if state:
            self.bus.write_byte_data(0x20, 0x12, current | (0b1 << pinNumber))
        else:
            self.bus.write_byte_data(0x20, 0x12, current & (0b1 << pinNumber) ^ current)
```

The variable port is equal to 0 when using the A pins and is equal to 1 when using the B pins. As you can see, the code simply does not include a case for setting the status of B pins.
To fix this, we added the following code at the same level as the `if port ==0:` line
```python
    if port ==1:
        self.bus.write_byte_data(0x20, 0x01, 0x00)
        current = self.bus.read_byte_data(0x20, 0x13)
        if state:
            self.bus.write_byte_data(0x20, 0x13, current | (0b1 << pinNumber))
        else:
            self.bus.write_byte_data(0x20, 0x13, current & (0b1 << pinNumber) ^ current)
```
To do this, we had to figure out mapping of different registries and look up documentation for smbus, which is what Slush uses to read and write data.
## Wednesday
The Programming team began shifting over to developing for the Perpetual Motion and Robotic Arm modules. This proved not to be a straightforward process. We had to rearrange monitors so that each group would have a touchscreen. I spent most of my time this day working with another group to figure out why their Pi was not booting with the touchscreen. By the end of the day, this was still unsolved.
## Thursday
I spent Thursday morning jumping around helping multiple groups with different problems. The touchscreen issue from yesterday had not yet resolved, so I worked towards solving that as well as helping a group who had to put together a slush engine and RPiMIB and a group who was having more miscellaneous problems. In the afternoon, I fixed the issue with the touchscreen. It seems there were 2 problems. One of the signal ports on the monitor seems to be broken, and the Slush engine had a poorly-made temperature sensor attached. The latter problem caused signal from the Pi to be blocked. These two issues disguised each other, making them more difficult to isolate. It seems that, in this troubleshooting, we broke a Raspberry Pi so that it will no longer boot, no matter the image.
[[images/TempSense_9-13-18.png]]
The image above is of the found sensor compared to an image of the correct sensor
## Friday
A number of issues had been found throughout the week. After some modifications to the RPiMIB, I tested them with the Logic Analyzer. Output seen in image below.
[[images/LogicAnalyzer_9-14-18.jpg]]
It seemed as though most of them were working, but one gave an I/O error no. 121. This error is not well-documented online. I spent most of the rest of the day isolating where this error was coming from, since it had occurred on another board (the one my partner and I are going to use). After swapping MIBs on a board which gave the error and one which did not, we concluded that the issue was not on the MIB, but on some other component in the setup. It is not yet known exactly which component this is, but I am planning on doing that next week.