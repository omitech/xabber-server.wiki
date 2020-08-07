Use the [current version](https://www.xabber.com/xabberserver/releases/xabberserver_installer.bin) of the script to update the server.

> Before the update please ensure that you turn off all services connected to the Xabber Server. 
>
> `sudo systemctl stop xabberserver`
>
> To be sure that all process are down - you can see it throws ps command:
>
> `ps aux | grep xabberserver`
>
> You will see the pid of processes connected to the Xabber Server.
>
> In case if it is some processes - you can kill them with following command:
>
> `sudo kill -9 NUM_OF_PROCCESS`
>
> You can also stop all processes connected with Xabber Server, if you are sure that it will not affect other services:
>
> `sudo killall -9 -u xabberserver`

Download the latest **Xabber Server installer**:

`wget https://www.xabber.com/xabberserver/releases/xabberserver_installer.bin`

Make installer executable:

`chmod +x xabberserver_installer.bin`

Run script as a **superuser** (recommended):

`sudo ./xabberserver_installer.bin`

Choose update option in the script menu

![Update option](https://github.com/redsolution/xabber-server/blob/master/update_menu.png)

To ensure that your Xabber Server updated correctly check log of systemctl:

`sudo systemctl status xabberserver`