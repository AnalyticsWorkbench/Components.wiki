## Too many clients: 
PostgresSQL capacity, 
1. find the PostgresSQL config file 
1. edit the line max_connections from 100 to 10000, then restart your post.

for the sewing up for server its even better to consider more max_connections.
![screenshot 2018-07-17 15 02](https://user-images.githubusercontent.com/17232450/42819517-1be8ec08-89d4-11e8-8e57-22844e9bde1b.png)

to find the address on the Mac run the command on terminal:
"ps aux | grep postgres"

then you can see the users and the pipelines, on -D (the -D means directory)you can find the address that by default is -D > /usr/local/var/postgres

