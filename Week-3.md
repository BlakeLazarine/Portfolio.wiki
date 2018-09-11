# Blake Lazarine Portfolio Week 3
## Monday:
Labor Day
## Tuesday:
When using the ODrive Motor controller system with Raspberry Pi’s, there has been an issue of the Pi rejecting the ODrive USB device. This can be fixed by running the command sudo udevadm trigger on the Pi after every connection of the ODrive to the Pi. This command refreshes the USB permissions on the Pi. However, this is not ideal. I wanted to find a way to have the Pi automatically run the command whenever the ODrive connects. I asked a friend (Nathan Wachholz) if he had any idea how to do this. Luckily, he did and gave me the name of a technique to look into. After a small amount of research I was able to implement this successfully and emailed the details to Mr. Harlow (seen below).
[[images/ODrive_Email_9-4-18.PNG]]
I then worked on setting up the first robotic arm module for mechatronics programming training. This included finding which ports which wires plug into, creating a few wires to use the desired plug, and figuring out how the pneumatic systems should be connected..
Wednesday:
I spent this day working more toward setting up the Robotic arm and began doing a similar setting-up of the perpetual-motion module. The process for this module is rather similar to that of the robotic arm, but is still somewhat different nonetheless.
[[images/Circuits_9-5-18.JPG]] [[images/Wires_9-5-18.JPG]]
## Thursday:
More time was spent today setting up the various modules. Today there began a scarcity of connectors and boards, prompting more time being spend soldering connections on needed components; for me, this was tinning power cables. Also, many of the power supply boards for the modules had a diagnostic circuit connected. This was no longer needed for what we are using them for, so I removed these circuits for use in other areas.
[[Motion_Machine_9-6-18.JPG]]
Later in the day, I worked on the Sonos connect in Mr. Miller’s room. He had wanted the Sonos to default to using input audio from the computer, which it was currently not doing. When I went to investigate, the Sonos software did not even display connection to the E11 Sonos device, despite having been previously set up. Reconnecting the device was not completely straightforward, but I got it working in time. The options to set the default audio input initially were not listed in the software. After some amount of digging around, a new tab just appeared with the setting I wanted. I am not entirely sure why this happened, but my guess is that the device needed to finish configuring itself. 
[[images/Sonos_9-6-18.JPG]]
## Friday:
Today I continued in setting up the programming training modules. We did not have any boards with both the Pi and slush engine correctly positioned, so we combined parts from different workstations. Now that there is a clear procedure for setting up the modules, I began recruiting other programming members so that the setting up could go more quickly. At the end of the day, I attempted to set up an encased motor for the ODrive, but the casing has some of its screw-holes a very tiny amount too close together. This error resulted in the screws needing to enter at a slight angle and being unable to enter completely.
[[images/ODrive_Case_9-7-18.JPG]]