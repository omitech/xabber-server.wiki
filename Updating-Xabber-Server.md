Use the new version of the script to update the server.

During the update please ensure that you turn off all services connected to the Xabber Server.



`sudo systemctl stop xabberserver`

To be sure that all process are down - you can see it throws ps command:

`ps aux | grep xabberserver`

You will see the pid of processes connected to the Xabber Server.

In case if it is some processes - you can kill them with following command:

`sudo kill -9 NUM_OF_PROCCESS`

You can also stop all processes connected with Xabber Server, if you are sure that it will not affect other services:

`sudo killall -9 -u xabberserver`