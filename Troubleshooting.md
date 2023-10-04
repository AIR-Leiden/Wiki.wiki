# Welcome! 
Welcome to the page that will not host all the answers to your questions, but hopefully help you a little on the way to it. 

We try to collect common issues here, and some of the resources that you can use to solve them. In case your issue is **not** listed, please reach out on Discord to find some help.

# I don't know the IP of my robot
The robots are connected to `wlan 3`, which assigns static hostnames to our robots. In case you cannot connect to the robot, please make sure you are connected to the same network, and that the robot is turned on. If you still cannot access the robot, look into connecting directly to the robot, or send a message on Discord.

# I want to install a new package/software
You are allowed to install new Python packages, but make sure you work in [virtual environments](https://virtualenv.pypa.io/en/latest/user_guide.html)! Only by exception we will allow the installation of new software packages, please reach out to the organizers before installing.

# My robot disconnected while I was ssh'd, and now my terminal is stuck
Make sure you empty the terminal buffer by pressing enter (perhaps, multiple times), then press `~ + .`. For more information, see [here](https://apple.stackexchange.com/questions/35524/what-can-i-do-when-my-ssh-session-is-stuck).
 