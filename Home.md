## Welcome ResultSet

ResultSet is a project based around array type data sets. I wrote the majority of the library as an Eloquent like class to query data held in JSON files. Later I used it with the output from SQL queries, creating object instances for each database row and storing them in the ResultSet held in memory, giving me an abstraction between data and logic and a fast way to get to the data without having to write queries every time. Because I held my instances of ResultSet in memory I would read from the database once and query the ResultSet multiple times, which made it fast! An older project that I had written that had multiple database queries, (and admittedly poor structure), when rewired using ResultSet went from seconds down to milliseconds - and that was on every page load!

Obviously a ResultSet is not for everybody - there are probably much better ways of working like structuring data better to start with, so that queries are required less, caching and I have not tested it with large datasets so it could run like a dog! But I like that I can take a set of data, create a ResultSet with it and have quite a powerful toolset to get at the data at my fingertips.

The ResultSet is a php ArrayObject at heart, with a bunch of methods to filter / query and manipulate the data held inside, either as objects or arrays (or both). There are no rockets involved, just plain old simple php that anyone could write, (mainly foreach loops), take a look. Its very simple to use, just create a new object or get an instance using a static method and pass in your data and start using.

## Table of contents
* 1.0 Getting started
 * [With Composer](https://github.com/barnabynorman/result-set/wiki/getting-started#with-composer)
 * [Without Composer](https://github.com/barnabynorman/result-set/wiki/getting-started#without-composer)
* 2.0 Populating a resultSet
  * [Getting an instance statically](https://github.com/barnabynorman/result-set/wiki/populating-a-resultset#getting-an-instance-statically)
  * [Creating a new instance](https://github.com/barnabynorman/result-set/wiki/populating-a-resultset#Creating-a-new-instance)
* 3.0 Limiting results
  * [Limit](https://github.com/barnabynorman/result-set/wiki/limiting-results#limit) To limit the number of results returned
  * [Between](https://github.com/barnabynorman/result-set/wiki/limiting-results#between) To get a range of items between two indexes
  * [First](https://github.com/barnabynorman/result-set/wiki/limiting-results#first) Returns the first item in the ResultSet
* 4.0 Finding and filtering
  * 4.1 [Where](https://github.com/barnabynorman/result-set/wiki/4.01-where)
  * 4.2 [WhereIn](https://github.com/barnabynorman/result-set/wiki/4.02-whereIn)
  * 4.3 [WhereOr](https://github.com/barnabynorman/result-set/wiki/4.03-whereOr)
  * 4.4 [WhereChild](https://github.com/barnabynorman/result-set/wiki/4.04-whereChild)
  * 4.5 [WhereSubField](https://github.com/barnabynorman/result-set/wiki/4.05-whereSubField)
  * 4.6 [Like](https://github.com/barnabynorman/result-set/wiki/4.06-like)
  * 4.7 [LikeChild](https://github.com/barnabynorman/result-set/wiki/4.07-likeChild)
  * 4.8 [KeyLike](https://github.com/barnabynorman/result-set/wiki/4.08-keyLike)
  * 4.9 [Ekil](https://github.com/barnabynorman/result-set/wiki/4.09-ekil)
  * 4.10 [Search](https://github.com/barnabynorman/result-set/wiki/4.10-search)
  * 4.11 [GreaterThan](https://github.com/barnabynorman/result-set/wiki/4.11-greaterThan)
  * 4.12 [LessThan](https://github.com/barnabynorman/result-set/wiki/4.12-lessThan)
  * 4.13 [Field](https://github.com/barnabynorman/result-set/wiki/4.13-field)
  * 4.14 [Fields](https://github.com/barnabynorman/result-set/wiki/4.14-fields)
  * 4.15 [Unique](https://github.com/barnabynorman/result-set/wiki/4.15-unique)
* 5.0 Joining data
  * 5.1 [InnerJoin](https://github.com/barnabynorman/result-set/wiki/5.1-innerJoin)
  * 5.2 [LeftOuterJoin](https://github.com/barnabynorman/result-set/wiki/5.2-leftOuterJoin)
* 6.0 Outputting data
  * 6.1 [OrderBy](https://github.com/barnabynorman/result-set/wiki/6.1-orderBy)
  * 6.2 [GroupBy](https://github.com/barnabynorman/result-set/wiki/6.2-groupBy)
  * 6.3 [GroupByChildField](https://github.com/barnabynorman/result-set/wiki/6.3-groupByChildField)
  * 6.4 [Sort](https://github.com/barnabynorman/result-set/wiki/6.4-sort)
  * 6.5 [ToArray](https://github.com/barnabynorman/result-set/wiki/6.5-toArray)
  * 6.6 [ToJson](https://github.com/barnabynorman/result-set/wiki/6.6-toJson)
* 7.0 Operations
  * 7.1 [CallMethod](https://github.com/barnabynorman/result-set/wiki/7.1-callMethod)
  * 7.2 [Each](https://github.com/barnabynorman/result-set/wiki/7.2-each)
