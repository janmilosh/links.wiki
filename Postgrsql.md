##### Start and stop the server:

http://stackoverflow.com/questions/7975556/how-to-start-postgresql-server-on-mac-os-x

To start postgres in the background:

```
$ pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start
```

To stop postgres:

```
$ pg_ctl -D /usr/local/var/postgres stop -s -m fast
```

To create a database:

```
$ creatdb formdata
```

(formdata is the db name)

To show the tables list:

```
$ formdata=#\dt
```