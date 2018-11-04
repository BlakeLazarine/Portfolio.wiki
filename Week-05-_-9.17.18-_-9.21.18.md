# Week 5
## Monday
Today I worked on software development for the robotic arm project example with my partner Alex Oaten. At first we ran into the issue of the program crashing a few moments after pressing the start button. Interestingly, the arm would home correctly before crashing. This issue was resolved by adding a few methods to the Stepper.py file
```python
    def getGPIOState(self, port, pin):
        return b.getIOState(port, pin)
    
    def setGPIOState(self, port, pin, state):
        return b.setIOState(port, pin, state)
    
    def stop(self):
        self.hardStop()
```
At the end of the day, we were working on using the electromagnet. The issue we ran into was the electromagnet not releasing. There was very clearly a change in the output pwm when told to release, but this did not have an effect. We determined the issue was of software origin by temporarily swapping images with another group who's electromagnet was working correctly. When using their image, our magnet worked correctly.
## Tuesday
Early on Alex and I figured out the issue with our electromagnet lied in the values told to be sent out of the pwm. The code was writing 'o' to the pin, but apparently actual 0 duty cycle is achieved by writing 1500. I then spent a rather large amount of time assisting another group in troubleshooting their electromagnet. At the end of the day, I was working on wiring up the pneumatics for lifting the arm. Throughout the day, I helped a number of people add images to their github wikis for their portfolio.
## Wednesday
I spent the day setting up the pneumatic system for raising the robotic arm. While there was little difficulty on the electronics side of things, we did run out of air fairly quickly. When looking into refilling our air supply, Alex and I found a new task in setting up a pneumatic network, connecting the air tanks to a single air compressor. We had to run pneumatic piping around the programming area, and split it a number of times. At the end of the day, we had the network set up but it seemed one of the tanks was not receiving as high pressure as were the others.
[[images/Tube_9-19-18.JPG]]
## Thursday 
I started the day by troubleshooting the issue of low pressure in one of the air tanks. This was causing the arm to not be able to lift itself. After a considerable amount of time spent troubleshooting, the issue was found to be solvable simply by spinning a knob on one of the air tanks. At the end of the day, I worked with Kenneth to set up the SSH keys for connecting the Pis to the surface tablets. We briefly worked on becoming familiar with the Wing IDE and were able to load files remotely from the Pi, but were not able to run them remotely.
## Friday
In the morning I worked primarily with Alex on setting up the robotic arm. We got to the point where every function of the arm was functional. However, we ran into an issue with button to raise/lower the arm also turning on the magnet and homing the arm. In troubleshooting this, we somehow found a way to cause the program to crash whenever we pressed a button. In the afternoon I worked with Leo to test how to set up multiple SSH keys on one given Pi as a way of allowing multiple Surface Tablets to develop on the same Pi. We also installed the premium version of Wing IDE on two tablets.