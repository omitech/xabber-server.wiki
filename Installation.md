## PostgreSQL installation
Xabber server use Postgresql database.

`apt-get update`

`apt-get install postgresql postgresql-contrib`

## Prepare database
Create user:

`createuser -P [username]`

Create database:

`createdb [db_name] -O [username]`
