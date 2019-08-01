## PostgreSQL installation
Xabber server use Postgresql database.
`apt-get update`
`apt-get install postgresql postgresql-contrib`

## Prepare database
Create user:
`createuser -P [username]`
Created database
`createdb [db_name] -O [username]`