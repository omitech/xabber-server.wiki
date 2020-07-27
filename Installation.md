## Xabber server installation
Download lastest **Xabber Server installer**:

`wget https://www.xabber.com/xabberserver/releases/xabberserver_installer.bin`

Make installer executable:

`chmod +x xabberserver_installer.bin`

Install Xabber server as a **superuser** (recommended):

`sudo ./xabberserver_installer.bin`

Or run installer from user:

`./xabberserver_installer.bin`

_If Xabber Server installation process starts without root permission, files are unpacked into user home directory._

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

## Configuring SSL
To enable all features of Xabber Server you need provide a valid SSL certificate.
If you don't have one, you can obtain a free **Let's Encrypt** certificate. To do it, use instruction below.

### Step 1

Install certbot on you server. If you have fresh version of Ubuntu or Debian:

`apt update`

`apt install certbot`

For other system you can find installation tips on official website of Certbot:

https://certbot.eff.org/

### Step 2
#### Without webserver
Now it's time to obtain certificate. If you don't have any webserver, running on your host machine, use standalone option to obtain certificate:

`sudo certbot certonly --standalone`

#### With webserver

If you have a webserver and you don't want to stop it, use:

`sudo certbot certonly --webroot`

##### Configuring webroot
###### Apache
If you are using apache - create file `/etc/apache2/conf-available/letsencrypt.conf`:

     Alias /.well-known/acme-challenge/ "/var/www/html/.well-known/acme-challenge/"
     <Directory "/var/www/html/">
     AllowOverride None
     Options MultiViews Indexes SymLinksIfOwnerMatch IncludesNoExec
     Require method GET POST OPTIONS
     </Directory>

After you need to enable config

`sudo a2enconf letsencrypt`

And reload apache

`sudo systemctl reload apache2`

For more information https://certbot.eff.org/

### Step 3

After you obtain your certificate - you need to copy certificate to installation directory. By default Xabber Server will be installed into `/opt/xabberserver/xabberserver/`.

You need to delete self-signed certificate.

`rm /opt/xabberserver/xabberserver/certs/server.pem`

After you need to create symlinks to Let's Encrypt certificate:

`ln -s /etc/letsencrypt/live/yourdomain.com/* /opt/xabberserver/xabberserver/certs/`

Ensure, what Xabber Server has access to certs. Change permissions for folders of letsencrypt:

`find /etc/letsencrypt/ -type d -exec chmod 755 {} \;`

Change permissions for *.pem files:

`find /etc/letsencrypt/archive/ -type f -exec chmod 644 {} \;`

Ensure, what your Xabber Server user can access files:

`chown -R xabberserver:xabberserver /opt/xabberserver/xabberserver/certs/`

After you need to restart service:

`sudo systemctl restart xabberserver.service`

## Configuring WebServer for Xabber Server UI
To access Xabber Server UI on http://yourdomain.com you need to install some of webservers and configure it to work properly with Xabber Server UI.

### Configuring Xabber Server UI
To setup Xabber Server UI component you need to add and change file /etc/xabber/xabber_server.ini

`  [panel]`

  `ip = 0.0.0.0`

  `port = 8000`

  `daemon = no`

  `pid_file = /opt/xabberserver/xabberserver/xabber_server.pid`

  `workers = 3`

  `debug = no`

  `log_dir =`


### Apache

#### Installing Apache
Install the Apache webserver and the necessary modules.

`sudo apt update`

`sudo apt install apache2`

Enable modules:

`sudo a2enmod headers proxy proxy_http ssl proxy_wstunnel rewrite`

Disable the placeholder site that comes with Apache:

`sudo a2dissite 000-default.conf`

#### Setting Apache

Create a file /etc/apache2/sites-available/001-site.conf with the following contents, replacing your.site.com with the DNS name of your site. This site will simply redirect all traffic from port 80 (HTTP) to port 443 (HTTPS).

    <VirtualHost *:80>
    ServerName your.site.com
    Redirect / https://your.site.com/
    </VirtualHost>

Create a file /etc/apache2/sites-available/001-site-ssl.conf with the following contents, replacing your.site.com with the DNS name of your site and /path/to/your/ssl-keys/ with the path to your SSL keys. This site will listen on port 443 (HTTPS), decrypt the connection, and pass on the HTTP requests to backend.

    <VirtualHost *:443>
    ServerName your.site.com

    ProxyPreserveHost On

    ProxyPass        /upload  http://127.0.0.1:5280/upload/
    ProxyPassReverse /upload  http://127.0.0.1:5280/upload/

    ProxyPass / http://localhost:8000/
    ProxyPassReverse / http://localhost:8000/
 
    SSLEngine On
    SSLCertificateFile /etc/letsencrypt/live/your.site.com/cert.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/your.site.com/privkey.pem

    </VirtualHost>

Enable both of the new sites:

`sudo a2ensite 001-site.conf`

`sudo a2ensite 001-site-ssl.conf`

`sudo service apache2 restart`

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




