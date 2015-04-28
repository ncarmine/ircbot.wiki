First, install ircd-hybrid:  
`sudo apt-get install ircd-hybrid`  
An example installation is shown below. Make sure to enter Y.
![Saying Y to install](http://i.imgur.com/24YXiVJ.png)

You will receive this throwback shadow screen. We suggest you say no, since we know the program will work if you enter no. We're not sure what the consequences are if you say yes.
![Throwback Time to say no](http://i.imgur.com/EjKcfmo.png)

Now the program will finish installing. Once it's installed you will be good to go. The connection for the server will be:  
127.0.0.1  
That's all you need to type to join the server.
![Finishing install](http://i.imgur.com/3XnOH3q.png)

Here's a quick look of how to join the server with irssi.
![Quickie Lookie](http://i.imgur.com/rdwVNk9.png)

If you would like to set the Message of The Day use:  
`sudo vim /etc/ircd-hybrid/ircd.motd`  
or  
`sudo nano /etc/ircd-hybrid/ircd.motd`

One issue that may arise is you or the bot may stall a few seconds before connecting to the server. If this is the case, you will not immediately see the Debian swirl (as part of the default motd), and you may see a message saying "No Ident Response" for a few seconds before connecting. In this situation, restart the server by typing:  
`sudo /etc/init.d/ircd-hybrid restart`


Below is a quick installation review. The most important thing to note is how to restart the server if you encounter any problems.

To install an IRC server on your linux device:  
`sudo apt-get install ircd-hybrid`  
Now you can get out your IRC client and join the server.  
To connect to the server use the IP address 127.0.0.1  
The port for the connection should already be set as 6667   

Reset the server with:  
`sudo /etc/init.d/ircd-hybrid restart`  
 
Now you're set to go with your IRC server  