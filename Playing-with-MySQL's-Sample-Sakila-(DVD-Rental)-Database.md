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
local dt_red = require "api.core.dtree_redis"
local json = require "api.core.json"
local red = redc.connect()
local dt = dt_red.new('SAKILA',red)
~~~

**tipp:** save this code as skeleton of your scripts

### View "staff_list"
~~~
CREATE VIEW staff_list
AS
SELECT 
  s.staff_id AS ID,
  CONCAT(s.first_name, _utf8' ', s.last_name) AS name,
  a.address AS address,
  a.postal_code AS `zip code`,
  a.phone AS phone,
  city.city AS city,
  country.country AS country,
  s.store_id AS SID
FROM staff AS s 
  JOIN address AS a ON s.address_id = a.address_id
  JOIN city ON a.city_id = city.city_id
  JOIN country ON city.country_id = country.country_id;
~~~
running the query the result is
~~~
mysql> SELECT * FROM staff_list;
+----+--------------+----------------------+----------+-------------+------------+-----------+-----+
| ID | name         | address              | zip code | phone       | city       | country   | SID |
+----+--------------+----------------------+----------+-------------+------------+-----------+-----+
|  1 | Mike Hillyer | 23 Workhaven Lane    |          | 14033335568 | Lethbridge | Canada    |   1 |
|  2 | Jon Stephens | 1411 Lillydale Drive |          | 6172235589  | Woodridge  | Australia |   2 |
+----+--------------+----------------------+----------+-------------+------------+-----------+-----+
~~~

1. Select staff
~~~
local res = dt:select{object="STAFF", fields={"staff_id","first_name","last_name","store_id","address_id"}}
~~~
output should be
~~~
{"STAFF":[{"last_name":"Hillyer","first_name":"Mike","staff_id":1,"address_id":3,"store_id":1},{"last_name":"Stephens","first_name":"Jon","staff_id":2,"address_id":4,"store_id":2}]}
~~~
2. Join adress, city and country
Add join statement to select
~~~
: join{object="ADDRESS", on="STAFF", fields={"address","postal_code","phone"}}
~~~
but it is will be not enough, because the following join 'city' needs address.city_id so you must add this field
~~~
: join{object="ADDRESS", on="STAFF", fields={"address","postal_code","phone","city_id"}}
~~~ 
similar to the above the code of the joins should be looks like this
~~~
: join{object="ADDRESS", on="STAFF", fields={"address","postal_code","phone","city_id"}}
   : join{object="CITY", on="ADDRESS", fields={"city","country_id"}}
      : join{object="COUNTRY", on="CITY", fields={"country"}}
~~~
3. Finalizing result
Now our result is good contains all the required fields, but we need a simplier structure
~~~
{
   "STAFF":[
      {
         "last_name":"Hillyer",
         "first_name":"Mike",
         "ADDRESS":[
            {
               "CITY":[
                  {
                     "COUNTRY":[
                        {
                           "country":"Canada"
                        }
                     ],
                     "country_id":20,
                     "city":"Lethbridge"
                  }
               ],
               "address":"23 Workhaven Lane",
               "city_id":300,
               "postal_code":"",
               "phone":"14033335568"
            }
         ],
         "staff_id":1,
         "address_id":3,
         "store_id":1
      },
      {
         "last_name":"Stephens",
         "first_name":"Jon",
         "ADDRESS":[
            {
               "CITY":[
                  {
                     "COUNTRY":[
                        {
                           "country":"Australia"
                        }
                     ],
                     "country_id":8,
                     "city":"Woodridge"
                  }
               ],
               "address":"1411 Lillydale Drive",
               "city_id":576,
               "postal_code":"",
               "phone":"6172235589"
            }
         ],
         "staff_id":2,
         "address_id":4,
         "store_id":2
      }
   ]
}
~~~
Using merge parameter will make the structuture closer to our goal. While all the joins attached to main select the code will be much simplier...
~~~
local res = 
     dt : select{object="STAFF", as="staff_list", fields={"staff_id","first_name","last_name","store_id","address_id"}}
	: join{object="ADDRESS", fields={"address","postal_code","phone","city_id"}, merge=true}
	: join{object="CITY", fields={"city","country_id"}, merge = true}
	: join{object="COUNTRY", fields={"country"}, merge = true}
~~~
The result is close to the final
~~~
{
   "staff_list":[
      {
         "country_id":20,
         "last_name":"Hillyer",
         "phone":"14033335568",
         "country":"Canada",
         "first_name":"Mike",
         "address":"23 Workhaven Lane",
         "city_id":300,
         "staff_id":1,
         "city":"Lethbridge",
         "address_id":3,
         "store_id":1,
         "postal_code":""
      },
      {
         "last_name":"Stephens",
         "country":"Australia",
         "first_name":"Jon",
         "country_id":8,
         "address":"1411 Lillydale Drive",
         "staff_id":2,
         "city":"Woodridge",
         "address_id":4,
         "city_id":576,
         "phone":"6172235589",
         "postal_code":"",
         "store_id":2
      }
   ]
}
~~~

Finally remove unneccesary fields
~~~
: func{
  function(t) 
    t:each(
      function(s)
	s.ID = s.staff_id
	s.name = s.first_name.." "..s.last_name
	s["zip code"] = s.postal_code
	s.SID = s.store_id
	------------------
	s.address_id = nil
	s.city_id = nil
	s.country_id = nil
	s.staff_id = nil
	s.store_id = nil
	s.first_name = nil
	s.last_name = nil
	s.postal_code = nil
      end
    )
  end
}
~~~

The result will match the original sql query result
~~~
[
   {
      "name":"Mike Hillyer",
      "zip code":"",
      "country":"Canada",
      "SID":1,
      "phone":"14033335568",
      "city":"Lethbridge",
      "ID":1,
      "address":"23 Workhaven Lane"
   },
   {
      "name":"Jon Stephens",
      "zip code":"",
      "country":"Australia",
      "phone":"6172235589",
      "SID":2,
      "city":"Woodridge",
      "ID":2,
      "address":"1411 Lillydale Drive"
   }
]
~~~

## Source code for tis chapter
~~~
package.path = "../?.lua;" .. package.path
local redc = require "api.core.redis_client_cli"
local dtc = require "api.core.dtcoll"
local dt_red = require "api.core.dtree_redis"
local json = require "api.core.json"

local red = redc.connect()
local dt = dt_red.new('SAKILA',red)

local res = dt:select{object="STAFF", as="staff_list", fields={"staff_id","first_name","last_name","store_id","address_id"}}
	: join{object="ADDRESS", fields={"address","postal_code","phone","city_id"}, merge=true}
	: join{object="CITY", fields={"city","country_id"}, merge = true}
	: join{object="COUNTRY", fields={"country"}, merge = true}
	: func{
		function(t) 
			t:each(
				function(s)
					s.ID = s.staff_id
					s.name = s.first_name.." "..s.last_name
					s["zip code"] = s.postal_code
					s.SID = s.store_id
					------------------
					s.address_id = nil
					s.city_id = nil
					s.country_id = nil
					s.staff_id = nil
					s.store_id = nil
					s.first_name = nil
					s.last_name = nil
					s.postal_code = nil
				end
			)
		end
	}
	
print(json.encode(res:content()))
~~~