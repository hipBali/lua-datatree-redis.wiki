# Recreating built-in views in Sakila database (Continued)

[The views](https://www3.ntu.edu.sg/home/ehchua/programming/sql/SampleDatabases.html#zz-2.2)

## View "customer_list"
~~~
CREATE VIEW customer_list
AS
SELECT 
  cu.customer_id AS ID,
  CONCAT(cu.first_name, _utf8' ', cu.last_name) AS name,
  a.address AS address,
  a.postal_code AS `zip code`,
  a.phone AS phone,
  city.city AS city,
  country.country AS country,
  IF(cu.active, _utf8'active', _utf8'') AS notes,
  cu.store_id AS SID
FROM customer AS cu 
  JOIN address AS a ON cu.address_id = a.address_id
  JOIN city ON a.city_id = city.city_id
  JOIN country ON city.country_id = country.country_id;
~~~
But the simpliest version is the 'lazy' way ... 
~~~
local res = dt:select{object="CUSTOMER"}
	: join{object="ADDRESS", merge=true}
	: join{object="CITY", merge = true}
	: join{object="COUNTRY", merge = true}
	: func{ function(t) 
		t:each( function(s)
			s.ID = s.customer_id
			s.name = s.first_name.." "..s.last_name
			s["zip code"] = s.postal_code
			s.notes = s.active==1 and 'active' or ""
			s.SID = s.store_id
			dtu.include(s,{"ID","name","zip code","address","city","phone","country","SID", "notes"})
		end)
	end}
~~~