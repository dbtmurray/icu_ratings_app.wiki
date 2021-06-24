Rails can handle some database migrations, but not all. For example, it can't deal with a table that no longer has an associated model.

As part of the [deployment](https://github.com/dbtmurray/icu_ratings_app/wiki/Deploy-the-app) step, capistrano ran `rake db:migrate`. This failed on 3 migrations involving OldPlayer. Those were deleted, and the rest of the migrations ran OK.

Still, we don't really need the migrations, and we do need the new data. So instead we can copy the database from the old server using `mysqldump`. We'll be missing one schema migration, which came up incidentally in the process of upgrading Rails, and which should be simple to add.

On the old machine: `mysqldump -uratings -p ratings_production > ~/ratings-20210624.sql`

On dev machine: `scp mjo@176.58.112.239:/home/mjo/ratings-20210624.sql ~/`; `scp ~/ratings-20210624.sql dmurray@ratings2:/home/dmurray/`

On new machine: 

(in MariaDB):

- delete old database `drop database ratings_production;`
- recreate empty database `create database ratings_production`;
- grant access to ratings user `GRANT ALL ON ratings_production.* to 'ratings'@localhost identified by '*********';`

(in the shell):

- restore the backup: `mysql -uratings -p ratings_production < ratings-20210624.sql`
- can check that we got some good data restored:
```
mysql -uratings -p -e 'select count(*) from ratings_production.tournaments';
Enter password: 
+----------+
| count(*) |
+----------+
|     1453 |
+----------+
```

- restore the missing migration (just added one new column): `RAILS_ENV=production bin/rake db:migrate`
    - actually I don't understand how rails knew this migration hadn't been done, but it hadn't (see output of `rake db:migrate:status`)




