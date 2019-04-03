# Week 28
## Monday
My work with the hoverboard motor is on pause until the improved encoder holder is completed, so I spent the morning performing odd jobs and helping people with their projects. I worked with Albert to try to isolate the cause of the jittering in the Gantry Game. His code had worked perfectly when running it from his laptop, but when trying to run it from a Raspberry Pi, it had the jittering problem. We think this is caused by the Pi not having enough processing power to keep up with the motion of the axes. Last week I suggested he use an open-loop back up option in situations where the calculations were taking too long. Today he added something similar where he planned out the entire trajectory before telling the arms to move.

I also helped Leo finalize and test his electronics. We used a circuit diagram to check if the connections for using and charging the batteries. When checking these connections with a multimeter, we found one instance where a relay was connected to the wrong part of the project and was able to quickly fix this.

In the afternoon I started looking into ODrive custom firmware development. There was a community post which claimed that someone had made a branch of the ODrive firmware which implemented using GPIO pins (such as for a limit switch). This branch does not have a compiled version, so I need to look into converting firmware code into a usable format. The ODrive documentation gives a way of doing this, but I ran into trouble when installing the required packages. The problems I encountered, however, give seemingly-useful error messages which should hopefully allow me to resolve the issue quickly. I also tried looking into the firmware code to see how I could use a limit switch but was not able to find anything useful in the amount of time I spent on it.
## Tuesday
Today I focused on the endeavor for creating custom firmware. I was able to make some progress in the errors when ```make``` is run in the Firmware directory. The first step was in renaming the file tup.config.detault to tup.config and uncommenting the line stating the board version. After this occurred I ran into a whole new set of errors. It seems like I do not have all the prerequisite packages for development. I noticed one of the errors mentioned trouble with python. The ODrive firmware development guide claims that running ```python --version``` should return version 3.7 or higher. I found 2 problems with this. Firstly, running python gave python2, not python3. Secondly, the version of python3 that is installed is 3.6, not 3.7. I solved this by editing the bashrc file to make python an alias for python3. I then attempted to upgrade my python3 to 3.7. I was able to do this, but in doing so accidentally removed an aspect of python which the whole of Ubuntu GUI relies on. So now my Surface functions solely as a terminal. While it is still functional, this is less than ideal. I spoke with Paul about fixing this and he says it seems doable but he does not have experience in this realm. Worst case scenario, I reinstall Ubuntu. Luckily, I can still use the terminal, so I can still edit files, use git, run ipython and odrivetool. I should be fine for the time being. After doing this I was still having errors with ```make```. When I ran ```sudo apt-get install gcc-arm-embedded``` I was greeted with an error stating that this process was trying to overwrite a file used by another package. I did some online searching and found what seems to be a solution. For a similar problem, the solution was to run
```
sudo dpkg -i --force-overwrite /var/cache/apt/archives/nvidia-340_340.107-0ubuntu0~gpu18.04.1_amd64.deb
```

```
sudo apt -f install
```
 I should be able to replace the long term with the one specific to my case. I was not able to test this by the end of the day but will do so next time I have the opportunity.
## Wednesday
Today I was only in the DPEA for 15 minutes or so before leaving for a field trip to the Montecito Bank and Trust data center. In this amount of time, though, I was able to test my idea from the end of yesterday with the long overwrite command. This was successful! It created ODriveFirmware.elf and ODriveFirmware.hex files which I should be able to easily send over to the ODrive board. Next I will look into using the GPIO pins on the ODrive.

The field trip was really interesting. We got to see the large IT setup and extensive security measures taken for bank datacenters. One thing that stood out to me was the similarity to the DPEA's datacenter and servers. Of course, the one at the bank was far more elaborate, but they both have the goals of storing and backing up data safely while providing connection and services to large numbers of connected devices. I predicted that there must be strong security mechanisms in place, but was still surprised while being told about how every single base seemed to be covered. I was also surprised by the extent of redundancy and resilience of the data, such as how replacement parts are ready on standby for when they are needed, or how a complete failure of the data center would cause only a brief period of system failure (moments for some functionality, a few hours for complete functionality).

## Thursday
When I first arrived today, the GUI had returned due to the kind and generous work of Paul Grosen. There was one problem, I had no terminal. I tried searching for my problem, and it seemed that people were using something called xterm to reinstall the standard terminal, but I could not find a way of installing xterm without having access to a terminal in the first place. I spent some more time troubleshooting this before Paul showed me that using specific key combinations you could temporarily switch to using Ubuntu in terminal mode. From here I could easily reinstall the standard terminal.

Today I worked on uploading and testing various 3rd-party versions of ODrive firmware. I followed an ODrive forum post regarding the use of endstops. A user named Wetmelon developed a branch of ODrive which made use of these a few months ago. I found the most recent version of this firmware and uploaded it to the board, but when I followed Wetmelon's instructions of usage, I was not able to find the options described. I tried using an older version of the branch, but when I did this I was not able to connect to the ODrive over USB.
[[images/Wk28.JPG]]
## Friday
In the morning I started by retry-ing the most recent version of the endstops firmware. I figured it was possible that Wetmelon simply moved the relating fields to a different location. After not very much searching I found them! I spent the rest of the day testing how to use the endstops. At first I was not able to see any signs of life, but switching GPIO pins seemed to work. It appears that GPIO pin 1 does not function (at least on the board I am using), but pin 2 does. When the pin is pressed while the motor is set to be running, a custom error is thrown, which stops the motion.

The process of setting up a limit-switch based endstop is as follows:
```python
import odrive
od = odrive.find_any()
od.axis1.min_endstop.config.gpio_num = 2
od.axis1.min_endstop.config.is_active_high = True
od.axis1.axis1.min_endstop.config.enabled = True
```