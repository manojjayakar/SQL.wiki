What Is the PARTITION BY Clause in SQL?

https://learnsql.com/blog/partition-by-with-over-sql/
The SQL PARTITION BY expression is a subclause of the OVER clause, which is used in almost all invocations of window functions like AVG(), MAX(), and RANK(). As many readers probably know, window functions operate on window frames which are sets of rows that can be different for each record in the query result. This is where the SQL PARTITION BY subclause comes in: it is used to define which records to make part of the window frame associated with each record of the result.

The best way to learn window functions is our interactive [Window Functions](https://learnsql.com/course/window-functions) course. There are 218 exercises that will teach you how window functions work, what functions there are, and how to apply them to real-world problems. You only need a web browser and some basic SQL knowledge.

This article explains the SQL PARTITION BY and its uses with examples. Since it is deeply related to window functions, you may first want to read some articles on window functions, like “[SQL Window Function Example With Explanations](https://learnsql.com/blog/sql-window-functions-examples/)” where you find a lot of examples. If you want to learn more about window functions, there is also



<html>
<body>
<!--StartFragment--><p style="box-sizing: border-box; color: rgb(45, 45, 45); font-family: oxygen, sans-serif; font-size: 18px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The first thing to focus on is the syntax. Here’s how to use the SQL<span> </span><code style="box-sizing: border-box; border-radius: 2px; padding: 2px 8px; background-color: rgb(238, 245, 255); font-weight: 500; color: rgb(68, 36, 169); font-family: &quot;fira code&quot;, monospace; font-size: 14px;">PARTITION BY</code><span> </span>clause:</p><div style="box-sizing: border-box; color: rgb(45, 45, 45); font-family: oxygen, sans-serif; font-size: 18px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div id="highlighter_530988" class="syntaxhighlighter nogutter  sql" style="box-sizing: border-box; position: relative;">

SELECT    <column>,    <window function=""> OVER(PARTITION BY <column> [ORDER BY <column>])FROM table;</column></column></window></column>
--


</div></div><!--EndFragment-->
</body>
</html>The first thing to focus on is the syntax. Here’s how to use the SQL PARTITION BY clause:

SELECT
    <column>,
    <window function=""> OVER(PARTITION BY <column> [ORDER BY <column>])
FROM table;
</column></column></window></column>
Let’s look at an example that uses a PARTITION BY clause. We will use the following table called car_list_prices:

car_make	car_model	car_type	car_price
Ford	Mondeo	premium	18200
Renault	Fuego	sport	16500
Citroen	Cactus	premium	19000
Ford	Falcon	low cost	8990
Ford	Galaxy	standard	12400
Renault	Megane	standard	14300
Citroen	Picasso	premium	23400
For each car, we want to obtain the make, the model, the price, the average price across all cars, and the average price over the same type of car (to get a better idea of how the price of a given car compared to other cars). Here’s the query:

SELECT
    car_make,
    car_model,
    car_price,
    AVG(car_price) OVER() AS "overall average price",
    AVG(car_price) OVER (PARTITION BY car_type) AS "car type average price"
FROM car_list_prices
The result of the query is the following:

car_make	car_model	car_price	overall average price	car type average price
Ford	Mondeo	18200	16112.85	8990.00
Renault	Fuego	16500	16112.85	20200.00
Citroen	Cactus	19000	16112.85	20200.00
Ford	Falcon	8990	16112.85	20200.00
Ford	Galaxy	12400	16112.85	16500.00
Renault	Megane	14300	16112.85	13350.00
Citroen	Picasso	23400	16112.85	13350.00
The above query uses two window functions. The first is used to calculate the average price across all cars in the price list. It uses the window function AVG() with an empty OVER clause as we see in the following expression:

AVG(car_price) OVER() AS "overall average price"
The second window function is used to calculate the average price of a specific car_type like standard, premium, sport, etc. This is where we use an OVER clause with a PARTITION BY subclause as we see in this expression:

AVG(car_price) OVER (PARTITION BY car_type) AS "car type average price"
The window functions are quite powerful, right? If you’d like to learn more by doing well-prepared exercises, I suggest the course [Window Functions](https://learnsql.com/course/window-functions), where you can learn about and become comfortable with using window functions in SQL databases.

Going Deep With the SQL PARTITION BY Clause
The GROUP BY clause groups a set of records based on criteria. This allows us to apply a function (for example, AVG() or MAX()) to groups of records to yield one result per group.

Don’t just read about window functions – practice what you’re learning. I recommend LearnSQL.com’s [Window Functions](https://learnsql.com/course/window-functions?itm_source=lsqlBlog&itm_campaign=_default&itm_medium=text&itm_content=course-window-functions-1) course. It’s a great hands-on way to dig into using analytical functions to power up your SQL.

As an example, say we want to obtain the average price and the top price for each make. Use the following query:

SELECT car_make,
       AVG(car_price) AS average_price,
       MAX(car_price) AS top_price
FROM   car_list_prices
GROUP BY car_make
Here is the result of this query:

car_make	average_price	top_price
Ford	13196	18200
Renault	15400	16500
Citroen	21200	23400
Compared to window functions, GROUP BY collapses individual records into a group. As a consequence, you cannot refer to any individual record field; that is, only the columns in the GROUP BY clause can be referenced.

For example, say you want to create a report with the model, the price, and the average price of the make. You cannot do this by using GROUP BY, because the individual records of each model are collapsed due to the clause GROUP BY car_make. For something like this, you need to use window functions, as we see in the following example:

SELECT car_make,
       car_model,
       car_price,
       AVG(car_price) OVER (PARTITION BY car_make) AS average_make
FROM   car_list_prices
The result of this query is the following:

car_make	car_model	car_price	average_make
Citroen	Picasso	23400	21200
Citroen	Cactus	19000	21200
Ford	Galaxy	12400	13196
Ford	Falcon	8990	13196
Ford	Mondeo	18200	13196
Renault	Megane	14300	15400
Renault	Fuego	16500	15400
For those who want to go deeper, I suggest the article “[“What Is the Difference Between a GROUP BY and a PARTITION BY?](https://learnsql.com/blog/difference-between-group-by-partition-by/)” with plenty of examples using aggregate and window functions.

In addition to the PARTITION BY clause, there is another clause called ORDER BY that establishes the order of the records within the window frame. Some window functions require an ORDER BY. For example, the LEAD() and the LAG() window functions need the record window to be ordered since they access the preceding or the next record from the current record.

A window frame is composed of several rows defined by the criteria in the PARTITION BY clause. However, we can specify limits or bounds to the window frame as we see in the following image:

How to Use the SQL PARTITION BY With OVER
The lower and upper bounds in the OVER clause may be:

UNBOUNDED PRECEDING
n PRECEDING
CURRENT ROW
n FOLLOWING
UNBOUNDED FOLLOWING
When we do not specify any bound in an OVER clause, its window frame is built based on some default boundary values. They depend on the syntax used to call the window function. The following table shows the default bounds of the window frame.

Syntax used	First Row in Window	Last Row in Window
Just empty OVER() clause	UNBOUNDED PRECEDING	UNBOUNDED FOLLOWING
OVER(PARTITION BY …)	UNBOUNDED PRECEDING	UNBOUNDED FOLLOWING
OVER(PARTITION BY … ORDER BY …)	UNBOUNDED PRECEDING	CURRENT ROW
There is a detailed article called “[SQL Window Functions Cheat Sheet](https://learnsql.com/blog/sql-window-functions-cheat-sheet/)” where you can find a lot of syntax details and examples about the different bounds of the window frame.

The SQL PARTITION BY Clause in Action
In this section, we show some examples of the SQL PARTITION BY clause. All are based on the table paris_london_flights, used by an airline to analyze the business results of this route for the years 2018 and 2019. Here’s a subset of the data:

aircraft_make	aircarft_model	flight_number	scheduled_departure	real_departure	scheduled_arrival	num_of_passengers	total_revenue
Boeing	757 300	FLP003	2019-01-30 15:00:00	2019-01-30 15:00:00	2019-01-30 15:00:00	260	82630.10
Boeing	737 200	FLP003	2019-02-01 15:00:00	2019-02-01 15:10:00	2019-02-01 15:55:00	195	58459.34
Airbus	A500	FLP003	2019-02-01 15:00:00	2019-02-01 15:03:00	2019-02-01 15:03:55	312	91570.87
Airbus	A500	FLP001	2019-10-28 05:00:00	2019-10-28 05:04:00	2019-10-28 05:55:00	298	87943.00
Boeing	737 200	FLP002	2019-10-28 09:00:00	2019-10-28 09:00:00	2019-10-28 09:55:00	178	56342.45
Example 1
The first query generates a report including the flight_number, aircraft_model with the quantity of passenger transported, and the total revenue. The query is below:

SELECT DISTINCT
       flight_number,
       aircraft_model,
    SUM(num_of_passengers) OVER (PARTITION BY flight_number, aircraft_model)
                                                            AS total_passengers,
    SUM(total_revenue) OVER (PARTITION BY flight_number, aircraft_model)
                                                            AS total_revenue
FROM paris_london_flights
ORDER BY flight_number, aircraft_model;
Since the total passengers transported and the total revenue are generated for each possible combination of flight_number and aircraft_model, we use the following PARTITION BY clause to generate a set of records with the same flight number and aircraft model:

OVER (PARTITION BY flight_number, aircraft_model)
Then, for each set of records, we apply window functions SUM(num_of_passengers) and SUM(total_revenue) to obtain the metrics total_passengers and total_revenue shown in the next result set.

flight_number	aircraft_model	total_passengers	total_revenue
FLP001	737 200	20481	6016060.82
FLP001	757 300	18389	5361126.23
FLP001	Airbus A500	53872	15892165.58
FLP002	737 200	21660	6297197.71
FLP002	757 300	16869	4951475.86
FLP002	Airbus A500	54627	16004812.16
FLP003	737 200	20098	5874892.44
FLP003	757 300	15708	4573379.28
FLP003	Airbus A500	57533	16712475.04
Example 2
In the next query, we show how the business evolves by comparing metrics from one month with those from the previous month. We create a report using window functions to show the monthly variation in passengers and revenue.

WITH year_month_data AS (
  SELECT DISTINCT
       EXTRACT(YEAR FROM scheduled_departure) AS year,
       EXTRACT(MONTH FROM scheduled_departure) AS month,
       SUM(number_of_passengers)
              OVER (PARTITION BY EXTRACT(YEAR FROM scheduled_departure),
                                  EXTRACT(MONTH FROM scheduled_departure)
                   ) AS passengers
   FROM  paris_london_flights
  ORDER BY 1, 2
)
SELECT  year,
        month,
     passengers,
     LAG(passengers) OVER (ORDER BY year, month) passengers_previous_month,
     passengers - LAG(passengers) OVER (ORDER BY year, month) AS passengers_delta
FROM year_month_data;