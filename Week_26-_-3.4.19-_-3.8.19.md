# Week 26
## Monday
Today my focus was on having the hoverboard motor operate while carrying a weight on the end. I started by taping the dysfunctional hoverboard motor to the end of the hoverboard arm. In order to successfully calibrate the encoder, I needed to set the calibration current to 40 amps. After this was done, I tried having the motor hold itself horizontally. It was able to do this fairly well but had a bit of a wobble. Also, this current was high enough where the fuse would blow after running for a short amount of time. Wanting to use a larger amount of current, I brought over the large power supply I had set up for the conference sand table. When I tried to calibrate the motor with this supply, I got an ERROR_MODULATION_MAGNITUDE, which I found on the ODrive forums to mean that the supply voltage was not high enough for the required calibration current. The problem was that the power supply could not produce such a huge amount of current in such a short amount of time, causing the voltage to drop momentarily. This could be resolved by using a LARGE capacitor, which would provide the voltage during that initial startup. However, we do not have large enough capacitors which are suited to handle a high enough voltage. Another solution would be to power the ODrive using the large batteries Leo is using on his project. Lucky for me, he is getting new ones, so I can use his old ones. He showed me how the batteries are set up and where all the connectors for them are. Because each battery puts out 12v, and I need a minimum of 24v, I used a few of the connectors to link the batteries in series and then plug into the ODrive. I was then able to successfully power the ODrive for long periods of time. I was not able to find a solution to the slight wobble at the horizontal, but the weight I have at the end is far greater than any which would be experienced on the intended project, so this is probably fine.
[[images/Week26/motorWeight.JPG]]
I then removed the motor I was using for weight and found it weighed about 6 pounds. I decided to connect 2 500g weights to the end of the arm and see how results differed. I found that if the arm was in a stable position, it remained so. But if it was struck, it would begin oscillating at a constant rate. Interestingly, I found that if instead of setting the position, I set the velocity to 0, the motor would not oscillate and would stay in position rather well. I think I could use this to design my own control loop in the future which sets the position, then once the motor is near it switches to velocity control. I would then repeatedly check for changes in position and go back into position control mode.
[[images/Week26/1kg.JPG]]
## Tuesday
Today I asked Paul to convert my Surface tablet into a Linux device, as Linux is considered to be far better than Windows for programming and working with ODrive. Unfortunately, while my device was being converted, I could not really work very much on my own project. Instead, I spent the morning performing odd-jobs. I cleaned up my desk and the one adjacent. I rummaged upper P1 for stray Hex Keys and put them in the holder. I soldered a few wires for the Guitar project and for the Conference Sand Table. I helped Theo install an encoder for the tilter-maze project. Finally, at the end of the morning, Paul completed the conversion, and I now was in possession of a Linux tablet. In the afternoon, I spent the first 1/2 of the period working with Dylan on a seemingly-problematic ODrive board. This was a new board which we just soldered the connectors onto. However, when we attempted to use the board, the motor on port 1 received ERROR_CURRENT_SENSE_SATURATION on attempted velocity control, which does not have great documentation on its meaning. Our current hope is that there is some remnant flux connecting two wires. The plan is to clean off the ODrive board with acetone and try again. Once this conclusion was reached, I went about installing programs onto my fresh tablet. When the day was over, I noticed that unless the tablet is unplugged, it will power on after instructed to shut down. This is not a serious problem, but if there is an easy fix it would be nice to resolve.
## Wednesday
I started the day getting more familiarized with the Linux environment on my surface. The default way of launching Pycharm on Linux is through running its shell file through a terminal. I tried to find a way of launching the program with the simple slick of a button on the taskbar but was not able to do so. I had Paul look into why the surface could not power all the way off, but he was not able to figure it out. It seems like we need to make some improvements to the Linux distribution before applying it to all the surfaces. I checked in with Dylan to see if washing the board gave good results, but it seems it did not. I created a new position control loop for the arm which uses the ideas I thought of on Monday. Testing this out showed it to be effective.
```python
def go_to(pos):
    if(abs(ax.get_pos() - pos) > 50):
        ax.set_pos(pos)
    elif(abs(ax.get_pos() - pos) > 5):
        ax.set_vel(4 * (pos  ax.get_pos()))
    elif:
        ax.set_vel(0)
```
## Thursday
When I got to class today, I noticed that one of the screws holding together the frame for the hoverboard motor had broken.

helped paul with tilt maze

MOXI event

## Friday
More working with Paul on tilt maze
Ran more testing on the tilt arm. 