### Database migration tips
#### Install `psql` client
Depending on OS:
* `sudo yum install postgresql96`
* `apt-get install postgresql-client-9.6`


#### Create db backup file
Dumps bridge-prod db to custom-format dump file `backup.dump`.

```bash
# -Fc writes as custom-format (easier to load back in to another db)
pg_dump \
   -Fc source_db_name > backup.dump \
   --host=mydb.myhost.com \
   --port=5432 \
   --username=dbuser \
   --password

# prompts for db password after running
```

#### Populate local database from backup file
Assumes database is available locally on port 5432. Prefer to manually drop and recreate database rather than using (`--clean` and `--create` options).
```
pg_restore \
  --no-acl --no-owner \
  --dbname=target_db_name \
  --username=dbuser \
  --password \
  --port=5432 \
  < backup.dump
```
