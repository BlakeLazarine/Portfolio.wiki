# Week 22
## Monday
Today was my first day back in engineering after 4 days of being gone. It was my goal to finally spin the hoverboard motor today, but I was not even able to produce the calibration sounds as I could last week. I finished connecting the hall effect sensor hoping that this would help solve my problem, but it did not. Part way through the day, I started showing Dylan how to use the ODrive. I showed him using the native systems with odrivetool as well as using the library I made. After doing this I did some investigation into diagnosing the hoverboard problems. When I print the motor data after I attempt calibrating, I see there is an error with code 0x0011, which I believe to be a combination of errors 0x0010 (ERROR_CONTROL_DEADLINE_MISSED) and 0x0001 (ERROR_PHASE_RESISTANCE_OUT_OF_RANGE). I started searching for these errors on the ODrive forums. From what I found, the most recent firmware version (0.4.7) is prone to having issues, so I decided to try downgrading my firmware to 0.4.6. It seems like the firmware loaded onto the ODrive board I was using a really old version of firmware (0.4.1). This would actually explain some of the other problems I was experiencing, so I decided to try upgrading the firmware to 0.4.7. This was taking a long time (it seems to have gotten stuck on stage 5/6 in flashing the new firmware) so I chose to let it run overnight and check on it in the morning.
## Tuesday
The first thing I did today was check on the firmware update. It was still stuck, so I forced the operation to cancel and tried again. This time, it completed within seconds. I spent most of the rest of the day teaching Albert about ODrive. I showed him the same things I did Dylan but in a little more detail. Since he is going to be using ODrive right away for his new task, we spent some time attaching a second ODrive board to the test bench so that we could both be working at the same time. While I move forward with the Hoverboard motor, Albert is going to get started on running two ODrive motors synchronized with each other.
## Wednesday
Today I tried to spin the motor now that it is in the new firmware. The hoverboard tutorial includes a few commands which were incompatible with the older firmware. Now, I am able to run them successfully. I compiled a list of all commands I need to run (using the hoverboard tutorial) for my own ease.
```python
odrv0.axis0.motor.config.pole_pairs = 15
odrv0.axis0.motor.config.resistance_calib_max_voltage = 4
odrv0.axis0.motor.config.requested_current_range = 25 #Requires config save and reboot
odrv0.axis0.motor.config.current_control_bandwidth = 100
odrv0.axis0.encoder.config.mode = ENCODER_MODE_HALL
odrv0.axis0.encoder.config.cpr = 90
odrv0.axis0.encoder.config.bandwidth = 100
odrv0.axis0.controller.config.pos_gain = 1
odrv0.axis0.controller.config.vel_gain = 0.02
odrv0.axis0.controller.config.vel_integrator_gain = 0.1
odrv0.axis0.controller.config.vel_limit = 1000
odrv0.axis0.controller.config.control_mode = CTRL_MODE_VELOCITY_CONTROL

odrv0.save_configuration()
odrv0.reboot()

# wait here
odrv0.axis0.requested_state = AXIS_STATE_MOTOR_CALIBRATION

odrv0.axis0.motor

# check for errors, proceed if none
odrv0.axis0.motor.config.pre_calibrated = True
odrv0.axis0.requested_state = AXIS_STATE_ENCODER_OFFSET_CALIBRATION
odrv0.axis0.encoder

# check for errors, proceed if none

odrv0.axis0.encoder.config.pre_calibrated = True
odrv0.save_configuration()
odrv0.reboot()

# wait

odrv0.axis0.requested_state = AXIS_STATE_CLOSED_LOOP_CONTROL
odrv0.axis0.controller.vel_setpoint = 120
```
When my first run through of these commands was not successful, I started investigating what individual parts do. I realized that in order to make any changes or retry calibration, I need to run 
```python
odrv0.axis0.motor.config.pre_calibrated = False
odrv0.axis0.encoder.config.pre_calibrated = False
odrv0.save_configuration()
odrv0.reboot()
```
This effectively works as a reboot for calibration and lets me try it again, paying more close attention to each part. Though I did not spin the motor today, I was able to see more signs of life (twitching on encoder calibration)
## Thursday
Today, I finally was able to spin the motor! I noticed that when I ran encoder calibration, I could hear the motor activating but not actually moving. Since I was able to successfully calibrate the motor, I decided to try running sensor less mode again. This time, it actually worked. I ran 10 amps through the motor and it moved! One thing I noticed, however, was that the motion was very clunky. The magnets used in the motor require a significant amount of force to jump between solenoids. This gave me an idea: maybe the encoder calibration needs more current. So I upped the calibration current to 10 amps before encoder calibration and it was able to move! However, it was very clunky and gave an error for bad cpr detection. I figured this may be fixable simply by further increasing the calibration current. So I increased it to 15 amps and this was successful. I could now run the motor in closed loop control. However, the motion was still clunky at low speeds and very loud at high speeds. Some of this vibration may be caused by lop-sidedness of the central axle which I plan on lathing down anyway.

In the afternoon, I tried replicating the motion and was at first unsuccessful. I  ran my setup procedure with calibration current at 15 amps but was having trouble with the motor calibration. This was ultimately solved, though, when I set the calibration current to 5 amps for motor calibration and then changed it to 15 for encoder calibration. I am not entirely sure why this works, my best guess is that the motor dislikes being sent so much current during motor calibration.
## Friday
This morning I did some more testing on spinning the hoverboard motor. I ran it at higher speeds to see how the sound changes. Running up to 600 speed units, the motor runs pretty quietly. But after this the loud noise starts. If I remove the metal grips holding the motor onto the table and instead hold it just with my hands, the sound goes away. This shows that the sound is not intrinsic to the motor but instead is caused by shaking the table. with making the rod centered or using a different system to hold the motor should help with this.

In the afternoon I was shown how to use the Guitar project for the donor party this evening. After being more acquainted with this, I moved the hoverboard motor and ODrive system over to the machine ship and set it up by a lathe. Unfortunately, at this moment I became unable to spin the motor, receiving an encoder error. I did not have time to fully troubleshoot this so I will get back to it first thing on Monday.