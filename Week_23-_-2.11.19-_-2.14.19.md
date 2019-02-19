# Week 23
## Monday
I started the day by attempting to run the ODrive motor in the lathe but was unable to get it to spin. I was consistently getting problems with the encoder. This was sometimes an illegal hall state or sometimes gave an issue with the measured counts per rotation. Near the end of first period I decided to take the ODrive back to P1 and run more experimentation. I was not able to find anything until the afternoon, at which point I found a makeshift solution. I remembered reading somewhere in the ODrive forums that another person had some success by simply setting the error to 0. Trying this, I found that I could overcome the illegal hall state error long enough to complete the encoder calibration. Afterward, I could run the motor for 10-50 seconds before the error returned. I created a loop in odrivetool which continually set the error to 0 and set the motor to run at a certain speed. This allowed the motor to spin indefinitely.
```python
def keep_chuggin():
     try:
         while(True):
             odrv0.axis1.error = 0
             odrv0.axis1.requested_state = AXIS_STATE_CLOSED_LOOP_CONTROL
             odrv0.axis1.controller.vel_setpoint = 600
     finally:
         pass
#to stop the motor, press ctrl C on the surface tablet and wait for the illegal hall state to reoccur
```
## Tuesday
In the morning I moved my setup back to the machine shop and put the hoverboard motor in the lathe. Though the process was long, I was ultimately able to cut down the off-center parts of the motor so that nothing would be lopsided. Unfortunately, the low speed of rotation made it difficult to achieve a clean finished product, but this is not a serious problem. I completed this near the end of morning and brought the motor back to P1. 

[[images/wk23.JPG]]
## Wednesday
I was not at school on Wednesday, but I heard from Moxi of problems happening with the Bernoulli project. I read the description of their troubleshooting and concluded that the problem lies with the encoder. I sent am email with my ideas to people at Moxi and in the DPEA and have since checked Mixpanel and believe my findings were correct. In the afternoon I worked with Albert to re-allign the tracks for the drawing machine. We found a process of slowly tightening the screws holding the tracks down so that they would be perfectly parallel.
## Thursday
I was not at school on Thursday.