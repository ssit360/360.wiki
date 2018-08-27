Welcome to the 360 wiki!

Importing from new table
```mysql
insert into users (`email`, `usn`, `wifi_username`, `wifi_password`, `portal_password`) select * FROM `std1` WHERE 1
```

```mysql
update `users` set email = lower(trim(email))
```