## Recreating built-in views in Sakila database

[The views](https://www3.ntu.edu.sg/home/ehchua/programming/sql/SampleDatabases.html#zz-2.2)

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

## Finalizing the result

### Solution #1
Remove unneccessary fields manually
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

### Solution #2
Remove unneccessary fields using dtcommon.exclude funtion
~~~
: func{
  function(t) 
    t:each(
      function(s)
	s.ID = s.staff_id
	s.name = s.first_name.." "..s.last_name
	s["zip code"] = s.postal_code
	s.SID = s.store_id
	dtu.exclude(s,{"address_id","city_id","country_id","staff_id","store_id","first_name","last_name","postal_code"})
      end
    )
  end
}
~~~

All solutions will produce the same result, which matches the original sql query result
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

### Solution #3

But the simpliest version is the 'lazy' way ... 
~~~
local res = dt:select{object="STAFF", as="staff_list"}
  : join{object="ADDRESS", merge=true}
  : join{object="CITY", merge = true}
  : join{object="COUNTRY", merge = true}
  : func{ function(t) 
    t:each( function(s)
      s.ID = s.staff_id
      s.name = s.first_name.." "..s.last_name
      s["zip code"] = s.postal_code
      s.SID = s.store_id
      dtu.include(s,{"ID","name","zip code","address","city","phone","country","SID"})
    end)
end}
~~~