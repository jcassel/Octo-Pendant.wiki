## Back ground:
The standard install of OctoPrint on a RaspberryPi is to use the imager to burn the OS on to an SD Card. This image includes a revers proxy called HAProxy and that allows for mapping of URLS and ports to the proper places virtually on the Pi. 

OctoPrint(a Python flask app) actually listens on port 5000 by default. In the standard image, it is setup to run and listen on the localhost IP of 127.0.0.1 and port 5000.  

For some reason the OctoPrint API Lib is really really slow making calls through the HAProxy on port 80. So to get a good working setup you need to open up port 5000 on the external IP address of your Pi. The easiest way to do that is to open it up to all IP interfaces. We will do this in a way that will not change any of your current workflows we will simply make the OctoPrint application also work on port 5000. Something to note, you should not use this to access your camera, it likely will not work when viewing the OctoPrint app over port 5000. The good news is we only want to access the API over port 5000 on the external IP. 

## Getting it done:
SSH into the system.

Confirm that it is not already open. 

`sudo netstat -tnlp`

```
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      639/sshd: /usr/sbin
tcp        0      0 127.0.0.1:5000          0.0.0.0:*               LISTEN      668/python
tcp6       0      0 :::22                   :::*                    LISTEN      639/sshd: /usr/sbin
tcp6       0      0 :::80                   :::*                    LISTEN      699/haproxy
tcp6       0      0 :::443                  :::*                    LISTEN      699/haproxy
```

`sudo nano /etc/systemd/system/octoprint.service`

Update the line that looks like this:  Enviornment="HOST=127.0.0.1"
To look like this: Enviornment="HOST=0.0.0.0"

`sudo systemctl restart octoprint.service `

As long as you get no errors, you are good to go to next step. 
If you get errors, you have to look at the above file you changed and fix it.

In my experience, a reboot is required to get this change to really work so lets do that now. 

`sudo reboot now`

This will disconnect your ssh session. 
reconnect once the pi has restarted. 

Test to see what is listening. You should now see the below. Note that the second line changed to 0.0.0.0 and it was 127.0.0.1 
sudo netstat -tnlp

```
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      639/sshd: /usr/sbin
tcp        0      0 0.0.0.0:5000            0.0.0.0:*               LISTEN      668/python
tcp6       0      0 :::22                   :::*                    LISTEN      639/sshd: /usr/sbin
tcp6       0      0 :::80                   :::*                    LISTEN      699/haproxy
tcp6       0      0 :::443                  :::*                    LISTEN      699/haproxy
```

You should now be able to connect to OctoPrint on port 5000 in the browser. 
