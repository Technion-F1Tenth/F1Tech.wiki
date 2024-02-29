Connecting to the car is simple enough. You first need to connect to the same WiFi. Inside the lab and during competitions you can use the TP-LINK_07CC network. The password should be `39705297`. 

Note: This WiFi doesn't have internet access due to Technion security policies. We're working on a better alternative but keep this in mind. **Under no circumstances should you connect the router using an Ethernet cable to get Internet access**.

You need to connect using SSH to the car. You can do that using VS Code [SSH extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) or alternatively directly in your terminal. The good thing about the VS Code extension is that it allows you to also easily access the filesystem to write and compile code. 

Before SSHing to the car it is recommended that you use a screen and keyboard to check that everything is in order. You can use the HDMI port and USB dongle to connect any peripherals. 

The command to connect to the terminal looks like `ssh car-username@[Car-IP-Address]`. An example is `ssh doof-wagon@192.168.0.100` which is the command to connect to doof wagon from the terminal when this was written. 

To do this you will need to know the car's IP. You can check it by going into the Settings page. See [here](https://help.ubuntu.com/stable/ubuntu-help/net-findip.html.en#:~:text=network)%20IP%20address-,Open%20the%20Activities%20overview%20and%20start%20typing%20Settings.,sidebar%20to%20open%20the%20panel.&text=Click%20the-,button%20next%20to%20the%20active%20connection,IP%20address%20and%20other%20details.) for more information.

It is recommended before attempting to SSH that the IP you're trying to connect is actually available. An easy way to do that is by using the `ping` command. An example would be `ping 192.168.0.100`. If your requests do not time out then you can go ahead and attempt to SSH. If not make sure both your computer and the car are connected to the same network. 
