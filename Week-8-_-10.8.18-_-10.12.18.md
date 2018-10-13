# Week 8
## Monday
Today I worked on setting up the remote development with Pycharm on the surface tablets. When there was a shortage of monitors to plug the Pis into, I took one from the 3D printer table. However this proved to no be as straightforward as one would expect. The monitor was rather old was incompatible with the resolution of video output by the Pi. After changing the resolution a few times I figured I would rather just use a different monitor from the other computer lab. Turns out, the image I was using which I thought was unaltered, actually had already been configured for remote development. At the end of the day, I wrote a batch file which connects to the Pi with SSH using putty. The user only needs to double click on this file and they can access the Pi's termit. I used Netsupport to push this file out to all of the student surface tablets.
## Tuesday
In the morning I went around the room helping people with setting up and using the Surface tablets as workstations. I also began working with a few other students to understand and better comment the board.py and L6470Registers.py files from the Slush engine. In the afternoon, I helped Kenneth troubleshoot the Infinity Mirror project. At the end it seemed like the left sensor was not working properly, so I soldered the correct ends to a fresh sensor to use as a replacement.
## Wednesday
I was not in the DPEA on Wednesday due to the altered schedule this week
## Thursday
Thursday morning, I tested a replacement sensor with the infinity mirror to determine if the issue was with the sensor. The replacement sensor worked perfectly! I artificially activated the sensor using a pair of pliers for their magnetic properties. Once this was done, I looked into physically replacing the sensor in the project, but this task appeared more daunting than it would be worth. I then began implementing a limit switch for the ODrive. I started this by using basic GPIO code on Pycharm with remote development. Doing this also increased my familiarity with remote development with Pycharm. In the afternoon, I modified the ODrive Ease library to include a method for homing. This technique involved moving until a mechanical stop is reached and reading the encoder value. The chassis is then sent over to the other side until a mechanical stop is reached. The code compares the encoder reading for the distance traveled with the expected length of the track.
```python
# method to home ODrive using where the chassis is mechanically stopped
# length is expected length of the track the ODrive takes
# set length to -1 if you do not want the ODrive to check its homing
# direction = 1 or -1 depending on which side of the track you want home to be at
# use direction = 1 if you want the track to be of only positive location values
def home(self, current, length, direction=1):
    self.set_current(current * -1 * direction)
    sleep(0.05)
    while is_busy():
        pass
    self.set_zero(self.get_pos())

    if not length == -1:
        self.set_current(current * 1 * direction)
        sleep(0.05)
        while is_busy():
            pass

        # end pos should be length
        if abs(self.get_pos() - length) > 50:
            print('ODrive could not home correctly')
            # maybe throw a more formal error here
            return False

    self.get_pos(0)
    print('ODrive homed correctly')
    return True

def is_busy(self):
    if(self.get_vel()) > 0:
        return False
    else:
        return True
```
## Friday
In the morning, I could not work more on the ODrive until Nathan and Jack were done setting up the electronics. To pass the time, I worked on soldering together a circuit board used to read signal from high power situations. Though I did not quite finish this, I almost completed the task. In the afternoon, the Guitar was ready for ODrive. However, we can into a number of issues. Firstly, it seemed as though one of the USB ports on the Raspberry pi was not working with the ODrive. Then, it seemed the encoder was not sending proper signals. On Monday, I will be setting up a troubleshooting rig to try to isolate the issue so that it can be resolved quickly.