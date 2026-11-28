----------- pgadmin4-web setup guide ---------------
https://github.com/a99divx/postgresql-pgadmin-web-wsl2-guide
----------------------------------------------------

hostname -I

sudo apt install -y postgresql postgresql-contrib
sudo service postgresql status
sudo service postgresql start
sudo service postgresql stop
sudo -u postgres psql

pg_lsclusters  -- cmd to list all available postgresql clusters, gives complete information about the cluster.


------------ psql cmds ----------------
\l 			--> list's all databases
\dt 			--> list all tables
\d table_name 		--> gives schema of that table
\c database_name 	--> connects to different database
\s 			--> psql cmd history
\q 			--> to quit psql
 
