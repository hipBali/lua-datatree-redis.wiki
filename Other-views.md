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
The table 'FILM_CATEGORY' has index named 'fk_film_category_category' with one segment 'category_id' but hasn't index with single segment 'film_id'. In this case the DataTree:join method cannot be used so we need find alternative way(s)

The datamodel allows to use FILM_CATEGORY as root of our query and this is a more optimized solution (in my opinion).
~~~
FILM_CATEGORY
	├── CATEGORY (PK - category_id)
	└── FILM (PK - film_id)
		└── FILM_ACTOR (idx_fk_film_id)
			└── ACTOR (PK - actor_id) 
~~~
The code uses link parameter in join which is a good choice to handle the 1:1 relationship betwwen the objects. This parameter also creates automaticly merges the two objects. Finally we can use dtcommon libraries include/exclude function to manipulate the result table.
~~~
local res = dt:select{object="FILM_CATEGORY"}
  : join{object="CATEGORY", link="category_id"}
  : join{object="FILM", link="film_id"}
  : join{object="FILM_ACTOR", index="idx_fk_film_id"}
  : join{object="ACTOR", on="FILM_ACTOR", merge=true}
  : func{ function(t) 
    t:each( function(s)
      local actors = {}
      dtc.new(s.FILM_ACTOR):each(
        function(a)
          table.insert(actors,
            a.first_name:lower():gsub("^%l", string.upper).." "..
            a.last_name:lower():gsub("^%l", string.upper)
          )
        end
      )
      s.actors = table.concat(actors,",")
      s.FID = s.film_id
      s.category = s.name
      s.price = s.rental_rate
      s.notes = s.active==1 and 'active' or ""
      s.SID = s.store_id
      dtu.include(s,{"FID","title","description","category","price","length","rating","actors"})
    end)
  end}
~~~
## View "sales_by_film_category"
Finally here is the last example using lots of DataTree features like SUM and ORDER_BY
~~~
local sales_by_film_category = {}
local res = dt : select{object="INVENTORY", fields={"inventory_id","film_id","rental_id"} }
  : join{object="FILM_CATEGORY", link="film_id"}
  : join{object="CATEGORY", link="category_id"}
  : join{object="RENTAL", on="INVENTORY", index="idx_fk_inventory_id", fields={"rental_id","sum"},
   call = function(rent, inv)
    local sum = 0
    for _,r in pairs(rent) do
      local ss = dt:select_ix{object="PAYMENT", index="fk_payment_rental", item=r.rental_id}
      sum = sum + dtc.new(ss):sum("amount")
    end
    inv.sum = (inv.sum or 0) + sum
  end}
  : func{ function(inv)
      inv:map("category_id"):each ( function(ic)
        local total  = dtc.new(ic):sum("sum")
        table.insert(sales_by_film_category, {category=ic[1].name, total_sales=total})
      end)
    table.sort(sales_by_film_category, function(a,b) return a.total_sales>b.total_sales end)
  end}
~~~
The result (stored in table sales_by_film_category) is equivalent to teh original view.
~~~
[
   {
      "total_sales":5314.21,
      "category":"Sports"
   },
   {
      "total_sales":4756.98,
      "category":"Sci-Fi"
   },
   {
      "total_sales":4656.3,
      "category":"Animation"
   },
   {
      "total_sales":4587.39,
      "category":"Drama"
   },
   {
      "total_sales":4383.58,
      "category":"Comedy"
   },
   {
      "total_sales":4375.85,
      "category":"Action"
   },
   {
      "total_sales":4351.62,
      "category":"New"
   },
   {
      "total_sales":4281.33,
      "category":"Games"
   },
   {
      "total_sales":4270.67,
      "category":"Foreign"
   },
   {
      "total_sales":4226.07,
      "category":"Family"
   },
   {
      "total_sales":4217.52,
      "category":"Documentary"
   },
   {
      "total_sales":3722.54,
      "category":"Horror"
   },
   {
      "total_sales":3655.55,
      "category":"Children"
   },
   {
      "total_sales":3639.59,
      "category":"Classics"
   },
   {
      "total_sales":3549.64,
      "category":"Travel"
   },
   {
      "total_sales":3417.72,
      "category":"Music"
   }
]
~~~ 