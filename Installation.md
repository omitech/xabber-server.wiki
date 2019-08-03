## Xabber server installation
Download lastest Xabber server installer:

`wget https://www.xabber.com/xabberserver/releases/xabberserver_installer.bin`

Make installer executable:

`chmod +x xabberserver_installer.bin`

Run installer from user:

`./xabberserver_installer.bin`

Or install Xabber server as a superuser:

`sudo ./xabberserver_installer.bin`

If Xabber server installation process was started without root permission, files are unpacked into user home directory.

## Database installation
Xabber server uses [PostgreSQL](https://www.postgresql.org/) database. To install it, run the following commands:

`sudo apt-get update`

`sudo apt-get install postgresql postgresql-contrib`

## Database preparation
Login as postgres user:

`sudo -i -u postgres`

Create user:

`createuser -P xabber_server_user`

Create database:

`createdb xabber_server_db -O xabber_server_user`

You will need this information later when configuring database connection.

## Set up Xabber Server
Subsequent installation steps are done via a web console, located at `http://yourdomain.com:8000` or `http://your_server_ip:8000` address.

### Step 1. Choose server domain
Domain is necessary to communicate with other XMPP servers. To make communication possible you'll need to have access to domain DNS settings. 

### Step 2. Create administrator account
You need an XMPP account to manage Xabber Server!

### Step 3. Connect to database
Here you'll need that database you've configured above

### Step 4. Configure DNS
Probably should be step 2, no?




