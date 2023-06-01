# Welcome! 
Welcome to the page that will not host all the answers to your questions, but hopefully help you a little on the way to it. 

We try to collect common issues here, and some of the resources that you can use to solve them. In case your issue is **not** listed, please reach out on Discord to find some help.

# I don't know the IP of my robot
This is a common issue, since we are using `wlan 3`, which assigns dynamic IP addresses to our robots. The best way to move forward is to connect your robot through HDMI, and check the IP locally with `ifconfig`. 

Alternatively, if you know the robot's MAC address, you can use `arp-scan` to find it.