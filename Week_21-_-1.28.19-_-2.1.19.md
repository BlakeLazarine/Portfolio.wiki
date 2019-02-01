# Week 21
## Monday
New project: hoverboard. Tried getting it to run sensorless. Did some research. Seems possible but complicated
Now that the Bernoulli is in Moxi, I am moving on to new projects. The first is to test out using the hoverboard motor with ODrive. The hoverboard motor uses a hall effect sensor rather than an encoder (for the time being at least) but this sensor does not have its wires connected to anything. We want to put the motor in a lathe and spin quickly so that the shaft can be perfectly centered. This should not require using a sensor as we just want to send current and precision is not super important. I looked on the ODrive documentation and forums and found that running motors in sensorless mode is possible but seems like a fairly convoluted process. I tried to get the hoverboard motor to run in sensorless mode but was not able to do so. Tomorrow I will try to get a normal ODrive motor to run sensorless just to prove it is possible.
## Tuesday
Today I tried running a normal motor to run sensorless. I made this happen once but was unable to repeat it. I could have the hoverboard motor make calibration noise but could not get it to run. I was having some weird things happen between the ODrive and the surface (connection difficulties, pauses in IPython when working with ODrive, etc.). I decided that tomorrow I would try connecting the ODrive to a Raspberry Pi to get around these problems.
## Wednesday
Today I tried running the normal motor in sensorless mode while the ODrive was connected to a Raspberry Pi. This worked and could be consistently repeated.
I would run these lines of code in odrivetool:
```python
odrv0.axis0.request_state = AXIS_STATE_MOTOR_CALIBRATION
odrv0.axis0.controller.config.control_mode = CTRL_MODE_CURRENT_CONTROL
odrv0.axis0.request_state = AXIS_STATE_SENSORLESS_CONTROL
odrv0.axis0.controller.current_setpoint = 10
```
I was still not able to get the hoverboard motor to spin. I decided to start working on the connector for the hall effect sensor. I worked on soldering the ends together but was not able to finish by the end of the day.

I am getting instructions for using Hoverboard motors with ODrive through this guide: https://github.com/madcowswe/ODrive/blob/master/docs/hoverboard.md
## Thursday
Not at school today
## Friday
Not at school today