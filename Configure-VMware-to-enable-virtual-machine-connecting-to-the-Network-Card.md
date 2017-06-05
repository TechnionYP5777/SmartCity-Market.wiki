When you run the application (server or client) on vmware, you should configure the virtual machine to connect directly to the Network Card (and not use NAT). The reason is because all the computers needs to be in the same network in order to communicate each other and with the scanner app.

This is how you do it:
## on VMware Workstation:

  1. In the upper toolbar press Edit --> Virtual Network Editor...

  2. In the widow that opened, first press on "change settings" button (at the bottom). you will need to give administrator privileges.

  3. in the list in the upper part of the window, choose "VMNet0" and press on "Automatic Settings..."

  4. In the sub window that opened, tick only the network card that you use in order to connect the internet

  5. press ok on all windows.

  6. In the upper toolbar press VM (under the desired vm) --> Settings ...

  7. In the widow that opened, choose "network adapter" from the list.

  8. Under "Network connection" (in the right part of the window), choose Custom ans select Vmnet0.

  9. ok on all windows and you're done!


## on VMware Player:

  1. Choose the desired vm from the list and press on "Edit virtual machine settings".

  2. In the widow that opened, choose "network adapter" from the list.

  3. Under "Network connection" (in the right part of the window), choose Bridged and press on "Configure Adapters" (you will need to give administrator privileges).

  4. In the sub window that opened, tick only the network card that you use in order to connect the internet

  5. press ok on all windows and you're done!
