## Welcome ResultSet

ResultSet is a project based around array type data sets. I wrote the majority of the library as an Eloquent like class to query data held in JSON files. Later I used it with the output from SQL queries, creating object instances for each database row and storing them in the ResultSet held in memory, giving me an abstraction between data and logic and a fast way to get to the data without having to write queries every time. Because I held my instances of ResultSet in memory I would read from the database once and query the ResultSet multiple times, which made it fast! An older project that I had written that had multiple database queries, (and admittedly poor structure), when rewired using ResultSet went from seconds down to milliseconds - and that was on every page load!

Obviously a ResultSet is not for everybody - there are probably much better ways of working like structuring data better to start with, so that queries are required less, caching and I have not tested it with large datasets so it could run like a dog! But I like that I can take a set of data, create a ResultSet with it and have quite a powerful toolset to get at the data at my fingertips.

The ResultSet is a php ArrayObject at heart, with a bunch of methods to filter / query and manipulate the data held inside, either as objects or arrays (or both). There are no rockets involved, just plain old simple php that anyone could write, (mainly foreach loops), take a look. Its very simple to use, just create a new object or get an instance using a static method and pass in your data and start using.

## Table of contents
* [Getting started](https://github.com/barnabynorman/result-set/wiki/getting-started)
  * [With Composer](#with-composer)
  * [Without Composer](#without-composer)
* Populating a ResultSet
  * [Getting an instance statically](https://github.com/barnabynorman/result-set/wiki/populating-a-resultset#getting-an-instance-statically)
  * [Creating a new instance](https://github.com/barnabynorman/result-set/wiki/populating-a-resultset#Creating-a-new-instance)
* Limiting results
  * [Limit](https://github.com/barnabynorman/result-set/wiki/limiting-results#limit) To limit the number of results returned
  * [Between](https://github.com/barnabynorman/result-set/wiki/limiting-results#between) To get a range of items between two indexes
  * [First](https://github.com/barnabynorman/result-set/wiki/limiting-results#first) Returns the first item in the ResultSet
