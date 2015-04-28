First start off by installing ircd-hybrid to do that you type:  
sudo apt-get install ircd-hybrid  
An example installation is shown below




apt-get install ircd-hybrid  
This will install an IRC server on your linux device.  
Now you can get out your IRC client and join the server.  
To connect to the server use the IP address 127.0.0.1  
The port for the connection should already be set as 6667  
If you would like to set the Message of The Day use:  
sudo vim /etc/ircd-hybrid/ircd.motd  
or  
sudo nano /etc/ircd-hybrid/ircd.motd
Reset the server with:  
sudo /etc/init.d/ircd-hybrid restart  
Now you're set to go with your IRC server  