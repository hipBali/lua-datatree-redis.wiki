# Playing with MySQL's Sample Salika (DVD Rental) Database

## Getting sample database

### Installation

[Sakila installation](https://dev.mysql.com/doc/sakila/en/sakila-installation.html)

[Sakila download](https://dev.mysql.com/doc/index-other.html)

[Sakila informations](https://www3.ntu.edu.sg/home/ehchua/programming/sql/SampleDatabases.html#zz-2.)

### Pumping data to Redis

Download and install [Lua-Pump-Redis](https://github.com/hipBali/lua-pump-redis.git)

Create working directory and create a loader script.
~~~
cd lua-pump-redis
mkdir sakila
cd sakila
nano sakila_loader.lua
~~~

This script will pump sakila data from MySql database to Redis storage.
~~~
package.path = "../src/?.lua;" .. package.path

local f_mysql = require "frommysql"

local conn = {
	host = "127.0.0.1",
	port = 3306,
	database = "sakila",
	user = "test",
	password = "test"
}

local model = f_mysql.getMySQLInfo(conn)
f_mysql.loadMySqlModel(conn, model )
~~~

Save the script (Ctrl+O and Ctrl+X to exit) and run it.
~~~
$ lua sakila_loader.lua
ACTOR - 200
ADDRESS - 603
CATEGORY - 16
CITY - 600
COUNTRY - 109
CUSTOMER - 599
FILM - 1000
FILM_ACTOR - 5462
FILM_CATEGORY - 1000
FILM_TEXT - 1000
INVENTORY - 4581
LANGUAGE - 6
PAYMENT - 16086
RENTAL - 16005
STAFF - 2
STORE - 2
~~~

Sakila now is ready to playing with it ...

## Trying to recreate built-in views in Sakila database

[The views](https://www3.ntu.edu.sg/home/ehchua/programming/sql/SampleDatabases.html#zz-2.2)

### Creating playground for Sakila db.
~~~
cd lua-datatree-redis/cli
mkdir sakila
cd sakila
~~~
The following modules will be needed for our tests.
~~~
package.path = "../?.lua;" .. package.path
local redc = require "api.core.redis_client_cli"
local dtc = require "api.core.dtcoll"
local dtu = require "api.core.dtcommon"
local dt_red = require "api.core.dtree_redis"
local json = require "api.core.json"
local red = redc.connect()
local dt = dt_red.new('SAKILA',red)

local res = ...

print(json.encode(res:content()))
~~~

**tipp:** save this code as skeleton of your scripts
