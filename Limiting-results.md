[Limit](#limit) To limit the number of results returned
[Between](#between) To get a range of items between two indexes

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
            [0] => Person Object
                (
                    [firstname] => Sophia
                    [lastname] => Ovchinin
                    [name] => Sophia Ovchinin
                )

            [1] => Person Object
                (
                    [firstname] => Lily
                    [lastname] => Jones
                    [name] => Lily Jones
                )

            [2] => Person Object
                (
                    [firstname] => Emily
                    [lastname] => Walsh
                    [name] => Emily Walsh
                )

        )

)
```
