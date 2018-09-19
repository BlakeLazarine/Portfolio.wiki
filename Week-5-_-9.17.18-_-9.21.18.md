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