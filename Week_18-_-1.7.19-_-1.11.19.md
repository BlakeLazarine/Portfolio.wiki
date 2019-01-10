# Week 18
## Monday
I started the day by replacing the stepper motor used for tilt in the Bernoulli (originally 50:1 gear ratio) with one that is 19:1 gear ratio. This was done so that the tilt would be faster and make less noise. However, the servo does skip when it is at too steep an angle, so its position reading can be incorrect.

I also worked today on having the fan turn off on when the project is not interacted with for a certain amount of time. To do this, I connected 3 wires between the arduino pins and the Slush GPIO then made modifications to the code of each.
Pi Code
```python
import time
import Slush

b = Slush.sBoard()
b.initGPIOState()
b.setIOState(0, 0, 0)

last_Activity = time.time()

while True:
    active_this_run = False

    if active_this_run:
        last_Activity = time.time()

    if time.time() - last_Activity > 30:
        b.setIOState(0, 0, 1)
```

Altered portion of Arduino code
```c
byte activityPin = 16;

void loop() {
  //this section reads input on the activity pin. If the pin has high voltage (from pi GPIO) the program will continue.
  //If it reads low voltage, the program will halt
  if (digitalRead(activityPin)) {
    analogWrite(fanPin, 255);
    inactiveMode = true;
    return;
  }
}
```

I noticed that once the fan turns off, turning it on requires more than just sending signal to the pin. It also requires the spinning of the fan speed knob. Tomorrow I will add a wake-up mode to this code.
## Tuesday
Today I looked into using a different stepper motor for the tilt. The one I found uses a 27:1 ratio, which hopefully will be enough to prevent it from skipping. We ordered this motor and hopefully it will arrive by the end of this week. I also added to the arduino code so that it would turn the fan on without needing to spin the knob.

```c
boolean inactiveMode = false;

void loop() {
  delay(500);

  //this section reads input on the activity pin. If the pin has high voltage (from pi GPIO) the program will continue.
  //If it reads low voltage, the program will halt
  if (digitalRead(activityPin)) {
    analogWrite(fanPin, 255);
    inactiveMode = true;
    return;
  }
  //this is to restart the fan once the inactivity sensor is enabled
  if(inactiveMode) {
    incrementPower();
  }
  inactiveMode = false;
}
```

I talked today with Mr. Shaeer about my project and he said we should look into using a limit switch on both ends of the tilt so that slipping is not a problem as we would not be relying on step values but instead using real limits. Knowing that this would require a fair amount of mechanical changes, I talked with Mr. Harlow about this before taking any action. He believed that the time and effort that would be required to make this change would not be worth the outcome, as the only thing that could happen is a limiting of the range of travel for the tilt, which is not a big deal. He suggested just having the tilt re-home every time the fan goes to sleep and including a way of allowing operators to force a re-home though pressing a combination of buttons on the joystick.

I wrote a python script to easily create joystick button combinations:
```python
import pygame.joystick
import pygame.event
import os

def check_combo(stick, buttons, num_buttons=11):
    for i in range(num_buttons):
        if i in buttons and not stick.get_button(i):
            break
        if i not in buttons and stick.get_button(i):
            break
    else:
        return True
    return False

if __name__ == "__main__":

    os.environ['SDL_VIDEODRIVER'] = "dummy"
    pygame.display.init()
    pygame.joystick.init()

    joy = pygame.joystick.Joystick(0)
    joy.init()

    while True:
        pygame.event.pump()
        print(check_combo(joy, [1, 3]))
```

## Wednesday
Today, I added code to have the tilt home whenever the project goes to sleep. I just copy and pasted the lines which home the tilt into the part of the code which detects sleep. I also put the continually-run part of the code in a try-finally loop so that whenever the code ends (even with ctrl+c) the fan turns off and the lateral motors moves the blower to the center of the track so that no problems occur in calibration on reboot (these would happen if the ODrive tries to calibrate while the blower was all the way at the end of the track).

Mr. Shaeer had me look into buying astroturf for covering the top of the project. I found a good item and purchased it after school today.

Molly and I worked on simplifying the wiring for the Bernoulli. We cut out a lot of excess wires and crimped together ends for maximum efficiency. We did not get through all the wiring today, but are off to a good start.
## Thursday
## Friday