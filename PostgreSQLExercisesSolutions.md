# Question Webpage

[PostgreSQL Exercises](https://pgexercises.com/)

# I. Basic

## Retrieve everything from a table

How can you retrieve all the information from the cd.facilities table?
[Link](https://pgexercises.com/questions/basic/selectall.html)

```sql
SELECT * FROM cd.facilities;
```


## Retrieve specific columns from a table

You want to print out a list of all of the facilities and their cost to members. 
How would you retrieve a list of only facility names and costs?
[Link](https://pgexercises.com/questions/basic/selectspecific.html)

```sql
SELECT name, membercost FROM cd.facilities
```


## Control which rows are retrieved

You want to print out a list of all of the facilities and their cost to members. 
How would you retrieve a list of only facility names and costs?
[Link](https://pgexercises.com/questions/basic/where.html)


```sql
SELECT * FROM cd.facilities WHERE membercost > 0;
```


## Control which rows are retrieved - part 2

How can you produce a list of facilities that charge a fee to members,
and that fee is less than 1/50th of the monthly maintenance cost?
Return the facid, facility name, member cost, and monthly maintenance of the facilities in question.
[Link](https://pgexercises.com/questions/basic/where2.html)

```sql
SELECT facid, name, membercost, monthlymaintenance 
FROM cd.facilities 
WHERE membercost >0 
AND membercost < monthlymaintenance/50;
```

## Basic string searches

How can you produce a list of all facilities with the word 'Tennis' in their name?
[Link](https://pgexercises.com/questions/basic/where3.html)

```sql
SELECT * FROM cd.facilities WHERE name LIKE '%Tennis%'
```


## Matching against multiple possible values

How can you retrieve the details of facilities with ID 1 and 5?
Try to do it without using the `OR` operator.
[Question](https://pgexercises.com/questions/basic/where4.html)

```sql
SELECT * FROM cd.facilities WHERE facid IN (1,5);
```


## Classify results into buckets

How can you produce a list of facilities, with each labelled as 'cheap' or 'expensive'
depending on if their monthly maintenance cost is more than $100?
Return the name and monthly maintenance of the facilities in question.
[Link](https://pgexercises.com/questions/basic/classify.html)

```sql
SELECT name, 
CASE WHEN monthlymaintenance > 100 THEN
'expensive'
ELSE
'cheap'
END  AS cost
FROM cd.facilities;
```


## Working with dates

How can you produce a list of members who joined after the start of September 2012? Return the memid,
surname, firstname, and joindate of the members in question.
[Link](https://pgexercises.com/questions/basic/date.html)

```sql
SELECT memid, surname, firstname, joindate FROM cd.members WHERE joindate >= '2012-09-01'
```

## Removing duplicates, and ordering results

How can you produce an ordered list of the first 10 surnames in the members table? 
The list must not contain duplicates.
[Link](https://pgexercises.com/questions/basic/unique.html)

```sql
SELECT DISTINCT surname FROM cd.members ORDER BY surname LIMIT 10;
```


## Combining results from multiple queries

You, for some reason, want a combined list of all surnames and all facility names. 
Yes, this is a contrived example :-). Produce that list!
[Link](https://pgexercises.com/questions/basic/union.html)

```sql
select surname from cd.members
union
select name from cd.facilities
```


## Simple aggregation 

You'd like to get the signup date of your last member. How can you retrieve this information?
[Link](https://pgexercises.com/questions/basic/agg.html)

```sql
select joindate as latest from cd.members order by joindate desc limit 1
```

## More aggregation

You'd like to get the first and last name of the last member(s) who signed up - not just the date.
How can you do that?
[Link](https://pgexercises.com/questions/basic/agg2.html)

```sql
select firstname, surname, joindate from cd.members order by joindate desc limit 1
```



# II. Jois and Subqueries


## Retrieve the start times of members' bookings

How can you produce a list of the start times for bookings by members named 'David Farrell'?
[Link](https://pgexercises.com/questions/joins/simplejoin.html)

```sql

```

## Work out the start times of bookings for tennis courts

How can you produce a list of the start times for bookings for tennis courts,
for the date '2012-09-21'? 
Return a list of start time and facility name pairings, ordered by the time.
[Link](https://pgexercises.com/questions/joins/simplejoin2.html)

```sql

```

## Produce a list of all members who have recommended another member

How can you output a list of all members who have recommended another member? 
Ensure that there are no duplicates in the list, and that results are ordered by (surname, firstname).
[Link](https://pgexercises.com/questions/joins/self.html)

Version 1, using `IN`.

```sql

```

Version 2, using `JOIN`.

```sql

```

## Produce a list of all members, along with their recommender

How can you output a list of all members, including the individual who recommended them (if any)? 
Ensure that results are ordered by (surname, firstname).
[Link](https://pgexercises.com/questions/joins/self2.html)

```sql

```






## Produce a list of all members who have used a tennis court

How can you produce a list of all members who have used a tennis court?
Include in your output the name of the court, and the name of the member formatted as a single column. 
Ensure no duplicate data, and order by the member name.
[Link](https://pgexercises.com/questions/joins/threejoin.html)

```sql

```




## Produce a list of costly bookings

How can you produce a list of bookings on the day of 2012-09-14 
which will cost the member (or guest) more than $30? 
Remember that guests have different costs to members (the listed costs are per half-hour 'slot'), 
and the guest user is always ID 0. 
Include in your output the name of the facility, the name of the member formatted as a single column,
and the cost. Order by descending cost, and do not use any subqueries.
[Link](https://pgexercises.com/questions/joins/threejoin2.html)

A versin with `WITH` (subquery).

```sql

```


With no subquery.

```sql

```


## Produce a list of all members, along with their recommender, using no joins.

How can you output a list of all members, including the individual who recommended them (if any), 
without using any joins? 
Ensure that there are no duplicates in the list, 
and that each firstname + surname pairing is formatted as a column and ordered.
[Link](https://pgexercises.com/questions/joins/sub.html)

First version, implicit join.

```sql

```

Version with subquery.
```sql

```


## Produce a list of costly bookings, using a subquery

The Produce a list of costly bookings exercise contained some messy logic:
we had to calculate the booking cost in both the WHERE clause and the CASE statement. 
Try to simplify this calculation using subqueries. For reference, the question was:

*How can you produce a list of bookings on the day of 2012-09-14 
which will cost the member (or guest) more than $30? 
Remember that guests have different costs to members (the listed costs are per half-hour 'slot'), 
and the guest user is always ID 0. 
Include in your output the name of the facility, 
the name of the member formatted as a single column, and the cost. Order by descending cost.*

[Link](https://pgexercises.com/questions/joins/tjsub.html)

```sql

```


# III. Modifying data

## Insert some data into a table

The club is adding a new facility - a spa. 
We need to add it into the facilities table. Use the following values:

* facid: 9, Name: 'Spa', membercost: 20, guestcost: 30, initialoutlay: 100000, monthlymaintenance: 800.

[Link](https://pgexercises.com/questions/updates/insert.html)

```sql

```



## Insert multiple rows of data into a table

In the previous exercise, you learned how to add a facility. 
Now you're going to add multiple facilities in one command. Use the following values:

* facid: 9, Name: 'Spa', membercost: 20, guestcost: 30, initialoutlay: 100000, monthlymaintenance: 800.
* facid: 10, Name: 'Squash Court 2', membercost: 3.5, guestcost: 17.5, initialoutlay: 5000, monthlymaintenance: 80.

[Link](https://pgexercises.com/questions/updates/insert2.html)

```sql

```



## Insert calculated data into a table

Let's try adding the spa to the facilities table again. 
This time, though, we want to automatically generate the value for the next facid, 
rather than specifying it as a constant. 
Use the following values for everything else:

* Name: 'Spa', membercost: 20, guestcost: 30, initialoutlay: 100000, monthlymaintenance: 800.

[Link](https://pgexercises.com/questions/updates/insert3.html)

```sql

```



## Update some existing data

We made a mistake when entering the data for the second tennis court. 
The initial outlay was 10000 rather than 8000: you need to alter the data to fix the error.
[Link](https://pgexercises.com/questions/updates/update.html)

```sql

```



## Update multiple rows and columns at the same time

We want to increase the price of the tennis courts for both members and guests. 
Update the costs to be 6 for members, and 30 for guests.
[Link](https://pgexercises.com/questions/updates/updatemultiple.html)

```sql

```



## Update a row based on the contents of another row

We want to alter the price of the second tennis court so that it costs 10% more than the first one. 
Try to do this without using constant values for the prices, 
so that we can reuse the statement if we want to.

[Link](https://pgexercises.com/questions/updates/updatecalculated.html)

```sql

```



## Delete all bookings

As part of a clearout of our database, we want to delete all bookings from the cd.bookings table.
How can we accomplish this?

[Link](https://pgexercises.com/questions/updates/delete.html)

```sql

```sql

```


## Delete based on a subquery

In our previous exercises, we deleted a specific member who had never made a booking.
How can we make that more general, to delete all members who have never made a booking?
[Link](https://pgexercises.com/questions/updates/deletewh2.html)

```sql

```


# IV. Aggregates


## Count the number of facilities

For our first foray into aggregates, we're going to stick to something simple.
We want to know how many facilities exist - simply produce a total count.
[Link](https://pgexercises.com/questions/aggregates/count.html)

```sql

```sql

```



## Count the number of recommendations each member makes.

Produce a count of the number of recommendations each member has made. Order by member ID.
[Link](https://pgexercises.com/questions/aggregates/count3.html)

```sql

```



## List the total slots booked per facility

Produce a list of the total number of slots booked per facility.
For now, just produce an output table consisting of facility id and slots, sorted by facility id.
[Link](https://pgexercises.com/questions/aggregates/fachours.html)

```sql

```



## List the total slots booked per facility in a given month

Produce a list of the total number of slots booked per facility in the month of September 2012.
Produce an output table consisting of facility id and slots, sorted by the number of slots.
[Link](https://pgexercises.com/questions/aggregates/fachoursbymonth.html)

```sql

```



## List the total slots booked per facility per month

Produce a list of the total number of slots booked per facility per month in the year of 2012.
Produce an output table consisting of facility id and slots, sorted by the id and month.
[Question](https://pgexercises.com/questions/aggregates/fachoursbymonth2.html)

```sql

```


## Find the count of members who have made at least one booking

Find the total number of members who have made at least one booking.
[Link](https://pgexercises.com/questions/aggregates/members1.html)

```sql

```


## List facilities with more than 1000 slots booked

Produce a list of facilities with more than 1000 slots booked.
Produce an output table consisting of facility id and hours, sorted by facility id.
[Link](https://pgexercises.com/questions/aggregates/fachours1a.html)

```sql

```


## Find the total revenue of each facility

Produce a list of facilities along with their total revenue.
The output table should consist of facility name and revenue, sorted by revenue.
Remember that there's a different cost for guests and members!
[Link](https://pgexercises.com/questions/aggregates/facrev.html)

```sql

```

## Find facilities with a total revenue less than 1000

Produce a list of facilities with a total revenue less than 1000.
Produce an output table consisting of facility name and revenue, sorted by revenue.
Remember that there's a different cost for guests and members!
[Link](https://pgexercises.com/questions/aggregates/facrev2.html)

```sql

```


## Output the facility id that has the highest number of slots booked

Output the facility id that has the highest number of slots booked.
For bonus points, try a version without a LIMIT clause. This version will probably look messy!
[Link](https://pgexercises.com/questions/aggregates/fachours2.html)

```sql

```

Without `LIMIT`.

Terrible first attempt:
```sql

```

With `WITH` clause:

```sql

```


## List the total slots booked per facility per month, part 2


Produce a list of the total number of slots booked per facility per month in the year of 2012. In this version, include output rows containing totals for all months per facility, and a total for all months for all facilities. The output table should consist of facility id, month and slots, sorted by the id and month. When calculating the aggregated values for all months and all facids, return null values in the month and facid columns.
[Link](https://pgexercises.com/questions/aggregates/fachoursbymonth3.html)

Version with `UNION`.
```sql

```

Clean version with `rollup`.
```sql

```

## List the total hours booked per named facility

Produce a list of the total number of hours booked per facility,
remembering that a slot lasts half an hour. 
The output table should consist of the facility id, name, and hours booked, sorted by facility id. 
Try formatting the hours to two decimal places.
[Link](https://pgexercises.com/questions/aggregates/fachours3.html)

```sql

```

## List each member's first booking after September 1st 2012

Produce a list of each member name, id, and their first booking after September 1st 2012.
Order by member ID.
[Link](https://pgexercises.com/questions/aggregates/nbooking.html)

```sql

```

Alternatively,

```sql

```


## Produce a list of member names, with each row containing the total member count

Produce a list of member names, with each row containing the total member count. Order by join date.
[Link](https://pgexercises.com/questions/aggregates/countmembers.html)

```sql

```

## Produce a numbered list of members

Produce a monotonically increasing numbered list of members, ordered by their date of joining.
Remember that member IDs are not guaranteed to be sequential.
[Link](https://pgexercises.com/questions/aggregates/nummembers.html)

```sql

```

## Output the facility id that has the highest number of slots booked, again

Output the facility id that has the highest number of slots booked.
Ensure that in the event of a tie, all tieing results get output.
[Link](https://pgexercises.com/questions/aggregates/fachours4.html)

Version that does not work with ties.
```sql

```

Using subquery.
```sql

```



## Rank members by (rounded) hours used

Produce a list of members, along with the number of hours they've booked in facilities,
rounded to the nearest ten hours.
Rank them by this rounded figure, producing output of first name, surname, rounded hours, rank.
Sort by rank, surname, and first name.

[Link](https://pgexercises.com/questions/aggregates/rankmembers.html)

```sql

```


## Find the top three revenue generating facilities

Produce a list of the top three revenue generating facilities (including ties).
Output facility name and rank, sorted by rank and facility name.
[Link](https://pgexercises.com/questions/aggregates/facrev3.html)

```sql

```



## Classify facilities by value

Classify facilities into equally sized groups of high, average, and low based on their revenue.
Order by classification and facility name.
[Link](https://pgexercises.com/questions/aggregates/classify.html)

Version tried with `rank()` and `count()` window function.
```sql

```

Version with `ntile()` windows function.
```sql

```


## Calculate the payback time for each facility

Based on the 3 complete months of data so far,
calculate the amount of time each facility will take to repay its cost of ownership.
Remember to take into account ongoing monthly maintenance.
Output facility name and payback time in months, order by facility name.
Don't worry about differences in month lengths, we're only looking for a rough value here!
[Link](https://pgexercises.com/questions/aggregates/payback.html)

```sql

```




## Calculate a rolling average of total revenue

For each day in August 2012, calculate a rolling average of total revenue over the previous 15 days.
Output should contain date and revenue columns, sorted by the date.
Remember to account for the possibility of a day having zero revenue.
This one's a bit tough, so don't be afraid to check out the hint!
[Link](https://pgexercises.com/questions/aggregates/rollingavg.html)

```sql

```




# V. Date

## Produce a timestamp for 1 a.m. on the 31st of August 2012

Produce a timestamp for 1 a.m. on the 31st of August 2012.
[Link](https://pgexercises.com/questions/date/timestamp.html)

```sql

```


## Subtract timestamps from each other

Find the result of subtracting 
the timestamp '2012-07-30 01:00:00' from the timestamp '2012-08-31 01:00:00'. 
[Link](https://pgexercises.com/questions/date/interval.html)

```sql

```


## Generate a list of all the dates in October 2012

Produce a list of all the dates in October 2012. They can be output as a timestamp (with time set to midnight) or a date.
[Link](https://pgexercises.com/questions/date/series.html)

```sql

```


## Get the day of the month from a timestamp

Get the day of the month from the timestamp '2012-08-31' as an integer.
[Link](https://pgexercises.com/questions/date/extract.html)

```sql

```


## Work out the number of seconds between timestamps

Work out the number of seconds between the timestamps '2012-08-31 01:00:00' and '2012-09-02 00:00:00'. 
[Link](https://pgexercises.com/questions/date/interval2.html)

```sql

```


## Work out the number of days in each month of 2012

For each month of the year in 2012, output the number of days in that month.
Format the output as an integer column containing the month of the year,
and a second column containing an interval data type.
[Link](https://pgexercises.com/questions/date/daysinmonth.html)

```sql

```


## Work out the number of days remaining in the month

For any given timestamp, work out the number of days remaining in the month.
The current day should count as a whole day, regardless of the time.
Use '2012-02-11 01:00:00' as an example timestamp for the purposes of making the answer.
Format the output as a single interval value.
[Link](https://pgexercises.com/questions/date/daysremaining.html)

```sql

```


## Work out the end time of bookings

Return a list of the start and end time of the last 10 bookings
(ordered by the time at which they end, followed by the time at which they start) in the system.
[Link](https://pgexercises.com/questions/date/endtimes.html)

```sql

```


## Return a count of bookings for each month

Return a count of bookings for each month, sorted by month
[Link](https://pgexercises.com/questions/date/bookingspermonth.html)

```sql

```


## Work out the utilisation percentage for each facility by month

Work out the utilisation percentage for each facility by month,
sorted by name and month, rounded to 1 decimal place. 
Opening time is 8am, closing time is 8.30pm.
You can treat every month as a full month, regardless of if there were some dates the club was not open.
[Link](https://pgexercises.com/questions/date/utilisationpermonth.html)

```sql

```



# VI. String


## Format the names of members

Output the names of all members, formatted as 'Surname, Firstname'
[Link](https://pgexercises.com/questions/string/concat.html)

```sql

```


## Find facilities by a name prefix

Find all facilities whose name begins with 'Tennis'. Retrieve all columns.
[Link](https://pgexercises.com/questions/string/like.html)

```sql

```


## Perform a case-insensitive search

Perform a case-insensitive search to find all facilities whose name begins with 'tennis'. 
Retrieve all columns.
[Link](https://pgexercises.com/questions/string/case.html)

```sql

```


## Find telephone numbers with parentheses


You've noticed that the club's member table has telephone numbers with very inconsistent formatting.
You'd like to find all the telephone numbers that contain parentheses,
returning the member ID and telephone number sorted by member ID.
[Link](https://pgexercises.com/questions/string/reg.html)

```sql

```


## Pad zip codes with leading zeroes

The zip codes in our example dataset have had leading zeroes
removed from them by virtue of being stored as a numeric type.
Retrieve all zip codes from the members table,
padding any zip codes less than 5 characters long with leading zeroes. 
Order by the new zip code.
[Link](https://pgexercises.com/questions/string/pad.html)

```sql

```


## Count the number of members whose surname starts with each letter of the alphabet

You'd like to produce a count of how many members you have
whose surname starts with each letter of the alphabet.
Sort by the letter, and don't worry about printing out a letter if the count is 0.
[Link](https://pgexercises.com/questions/string/substr.html)

```sql

```


## Clean up telephone numbers

The telephone numbers in the database are very inconsistently formatted.
You'd like to print a list of member ids and numbers
that have had '-','(',')', and ' ' characters removed. Order by member id.
[Link](https://pgexercises.com/questions/string/translate.html)

```sql

```





# VII. Recursive

## Find the upward recommendation chain for member ID 27

[Question](https://pgexercises.com/questions/recursive/getupward.html)

```sql

```

## Find the downward recommendation chain for member ID 1

[Question](https://pgexercises.com/questions/recursive/getdownward.html)

```sql

```

## Produce a CTE that can return the upward recommendation chain for any member

[Quetion](https://pgexercises.com/questions/recursive/getupwardall.html)

```sql

```