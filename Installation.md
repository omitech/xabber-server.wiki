## PostgreSQL installation
Xabber server use Postgresql database.

`sudo apt-get update`

`sudo apt-get install postgresql postgresql-contrib`

## Prepare database
Login as postgres user:

`sudo -i -u postgres`

Create user:

`createuser -P [username]`

Create database:

`createdb [db_name] -O [username]`
