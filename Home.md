Welcome to the backgammon_api wiki!

## Clone repository
```
$ git@github.com:dezsovarga/backgammon_api.git
```
## Install docker images 
```
$ sudo docker run -d --name rabbitmq -p 61613:61613 -p 5672:5672 -p 15672:15672 itzg/rabbitmq-stomp
$ sudo docker run --name bg-mysql -e MYSQL_ROOT_PASSWORD=lepedo -v ~/github/backgammon/mysql-docker-data:/var/lib/mysql -p 3306:3306 -d mysql
$ sudo docker run -dit --name bg-apache-app -p 8082:80 -v "$PWD":/usr/local/apache2/htdocs/ httpd:2.4
```
## Start docker processes
```
$ sudo docker start $(sudo docker ps -qa)
```
## Start mysql command line
```
sudo docker run -it --link bg-mysql:mysql --rm mysql sh -c 'exec mysql -h"$MYSQL_PORT_3306_TCP_ADDR" -P"$MYSQL_PORT_3306_TCP_PORT" -uroot -p"$MYSQL_ENV_MYSQL_ROOT_PASSWORD"'
```