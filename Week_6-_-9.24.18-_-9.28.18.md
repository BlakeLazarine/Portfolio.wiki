# Week 6
## Monday
Monday Morning, Leo and I showed a mentor the setup with the Pi SSH keys and the Wing IDE. We tested the built-in debugger and demonstrated Wing's remote development. Additionally, Alex and I figured out why our program for the robotic arm would crash whenever a button was pressed and solved the issue. We did this by comparing our main.py file with the one on github. This revealed how our code differed and made fixing our issue very easy. We began the process of automating the arm's actions. In the afternoon, I worked with Leo on preparing a Surface tablet for imaging. I also attached the encased ODrive Motor to the ODrive testing setup. The first implementation of ODrive is expected to be with the Guitar project, so we are beginning to simulate the ODrive's actions independently.
## Tuesday
I spent the day preparing the ODrive for use in the Guitar project. I started the day by Soldering on the appropriate connectors to the end of the wires on the ODrive board. The original connectors were slightly larger than desired, so the correct ones were ordered as replacements. I then installed all ODrive on a Pi at my workstation. I tested the setup and ran into a few issues but was able to resolve all but one by the end of the day. The challenge I was working to overcome at the end of the day was importing the library I had made while using ipython. The program claims to import the file but does not recognize the object I define in the file. I should hopefully be able to resolve this with relative ease with some more research.
[[images/Wires_9-25-18.JPG]]
## Wednesday
Today I continued working with preparing the ODrive for being used in the guitar. I found the solution to the import issue from yesterday and was able to use my library as desired. I modified various gains and limits on the ODrive to find its maximum speed. While I was not able to quantify these results, it seems the ODrive will be plenty fast for its purpose in the guitar. I spoke with some students working on the guitar to plan how to fit the ODrive into the project. We came up with a few ideas but did not commit to any before the class was over.
## Thursday
Thursday morning the guitar group recruited a design student to CAD a model for the two mounts required to attach the ODrive board into the guitar project. We decided it would be best to stack the two power supplies. This would require a new platform, which would need to be designed. In the afternoon, we worked on replacing the stepper motor in the project with an ODrive motor. Due to spacial restraints, this turned out to be a rather involved process. We had to remove the entire guitar from the project, carefully detach the pneumatic pistons, and then remove the stepper motor part. Once removing the slider, we decided to leave it out of the project for testing.
Stepper:
[[images/Stepper_9-27-18.JPG]]
Before:
[[images/Guitar_in_9-27-18.JPG]]
After:
[[images/Guitar_out_9-27-18.JPG]]
Slider:
[[images/Slider_9-27-18.JPG]]
## Friday
Today I focused on testing the ODrive on the guitar slider. I was mostly stress testing the motor to see if it would be fast enough.
```python
import odrive
import odrive_test

odrv = odrive.find_any()
ax = odrive_test.ODrive_Axis(odrv.axis0)
ax.set_vel_limit(2000000)
ax.set_curr_limit(20)
ax.set_pos_gain(50)

for i in range(20):
    ax.set_pos(-20000)
    while(abs(ax.get_pos() + 20000) > 300):
        pass
    ax.set_pos(20000)
    while(abs(ax.get_pos() - 20000) > 300):
        pass
```
This causes the motor to move the chassis back and forth very quickly. It was determined this would work well in the guitar. The next thing to test is how accurate the setup is when moving at these speeds.
https://photos.app.goo.gl/pAeUFZpj9wCQx74N8