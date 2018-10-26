* [Limit](#limit) To limit the number of results returned
* [Between](#between) To get a range of items between two indexes
* [First](#first) Returns the first item in the ResultSet

### Limit

```php
resultSet limit(Integer noOfItems)
```

Use limit() to limit the number of items returned. It will return items in the ResultSet in the order that they are stored beginning with the first item up to the limit specified in noOfItems.

Any limit higher than the number of items in the ResultSet will return all items.


> *Underneath the hood limit() is a wrapper for between() beginning at 0 and ending with noOfItems*


```php
$people = [
  (object) ['firstname' => 'Sophia', 'lastname' => 'Ovchinin'],
  (object) ['firstname' => 'Lily', 'lastname' => 'Jones'],
  (object) ['firstname' => 'Emily', 'lastname' => 'Walsh'],
  (object) ['firstname' => 'Oliver', 'lastname' => 'Jones'],
  (object) ['firstname' => 'Noah', 'lastname' => 'Clifton'],
  (object) ['firstname' => 'George', 'lastname' => 'Shephard'],
];

$peopleRs = ResultSet::getInstance($people);

print_r($peopleRs->limit(3));
```

```bash
ResultSet\ResultSet Object
(
    [storage:ArrayObject:private] => Array
        (
            [0] => stdClass Object
                (
                    [firstname] => Sophia
                    [lastname] => Ovchinin
                )

            [1] => stdClass Object
                (
                    [firstname] => Lily
                    [lastname] => Jones
                )

            [2] => stdClass Object
                (
                    [firstname] => Emily
                    [lastname] => Walsh
                )

        )

)
```
Providing a minus integer for noOfItems will result in that number of records returned from the tail of the provided ResultSet

```php
print_r($peopleRs->limit(3));
```

```bash
ResultSet\ResultSet Object
(
    [storage:ArrayObject:private] => Array
        (
            [0] => stdClass Object
                (
                    [firstname] => Noah
                    [lastname] => Clifton
                )

            [1] => stdClass Object
                (
                    [firstname] => George
                    [lastname] => Shephard
                )

        )

)
```


### Between

```php
resultSet between(Integer firstItem, Integer lastItem)
```

Use between() to return a range of items. It will return items from the ResultSet in the order that they are stored beginning with the firstItem through to the lastItem.

```php
$people = [
  (object) ['firstname' => 'Sophia', 'lastname' => 'Ovchinin'],
  (object) ['firstname' => 'Lily', 'lastname' => 'Jones'],
  (object) ['firstname' => 'Emily', 'lastname' => 'Walsh'],
  (object) ['firstname' => 'Oliver', 'lastname' => 'Jones'],
  (object) ['firstname' => 'Noah', 'lastname' => 'Clifton'],
  (object) ['firstname' => 'George', 'lastname' => 'Shephard'],
];

$peopleRs = ResultSet::getInstance($people);

print_r($peopleRs->between(1, 3));
```

```bash
ResultSet\ResultSet Object
(
    [storage:ArrayObject:private] => Array
        (
            [0] => stdClass Object
                (
                    [firstname] => Lily
                    [lastname] => Jones
                )

            [1] => stdClass Object
                (
                    [firstname] => Emily
                    [lastname] => Walsh
                )

        )

)
```

### First

```php
mixed first()
```

Use first() to return the first item in the ResultSet as an item, not a ResultSet.

```php
$people = [
  (object) ['firstname' => 'Sophia', 'lastname' => 'Ovchinin'],
  (object) ['firstname' => 'Lily', 'lastname' => 'Jones'],
  (object) ['firstname' => 'Emily', 'lastname' => 'Walsh'],
  (object) ['firstname' => 'Oliver', 'lastname' => 'Jones'],
  (object) ['firstname' => 'Noah', 'lastname' => 'Clifton'],
  (object) ['firstname' => 'George', 'lastname' => 'Shephard'],
];

$peopleRs = ResultSet::getInstance($people);

print_r($peopleRs->first());
```

```bash
stdClass Object
(
    [firstname] => Sophia
    [lastname] => Ovchinin
)
```

> *first() can be thought of as using reset() on an array*