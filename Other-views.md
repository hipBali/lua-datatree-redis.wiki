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

## View "nicer_but_slower_film_list"
~~~
CREATE VIEW nicer_but_slower_film_list
AS
SELECT 
  film.film_id AS FID,
  film.title AS title,
  film.description AS description,
  category.name AS category,
  film.rental_rate AS price,
  film.length AS length,
  film.rating AS rating,
  GROUP_CONCAT(
    CONCAT(
       CONCAT(UCASE(SUBSTR(actor.first_name, 1, 1)),   -- first_name initial-cap
              LCASE(SUBSTR(actor.first_name, 2, LENGTH(actor.first_name))),
       _utf8' ',                                       -- space
       CONCAT(UCASE(SUBSTR(actor.last_name, 1, 1)),    -- last_name initial-cap
              LCASE(SUBSTR(actor.last_name, 2, LENGTH(actor.last_name))))))  -- end of outer CONCAT
    SEPARATOR ', ') AS actors
FROM category 
  LEFT JOIN film_category ON category.category_id = film_category.category_id 
  LEFT JOIN film ON film_category.film_id = film.film_id
  JOIN film_actor ON film.film_id = film_actor.film_id
  JOIN actor ON film_actor.actor_id = actor.actor_id
GROUP BY film.film_id;
~~~