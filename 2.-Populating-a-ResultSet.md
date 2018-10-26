* [Creating a new instance](#Creating-a-new-instance)
* [Getting an instance statically](#Getting-an-instance-statically)

For array data they both work the same, but for non-array data [Get your instance statically](#Getting-an-instance-statically).

### Getting an instance statically (preferred method)
This is the preferred way if you have non-array data as it attempts get values from the data passed to return a ResultSet, and it works just as well with array data too!

#### Simple example
```php
$someData = ['One', 'Two', 'Three'];
$someDataRs = ResultSet::getInstance($someDataRs);

print_r($someDataRs);
```

```bash
ResultSet\ResultSet Object
(
    [storage:ArrayObject:private] => Array
        (
            [0] => One
            [1] => Two
            [2] => Three
        )

)
```

#### With objects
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

print_r($peopleRs);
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

            [3] => stdClass Object
                (
                    [firstname] => Oliver
                    [lastname] => Jones
                )

            [4] => stdClass Object
                (
                    [firstname] => Noah
                    [lastname] => Clifton
                )

            [5] => stdClass Object
                (
                    [firstname] => George
                    [lastname] => Shephard
                )

        )

)
```

### Creating a new instance
This is the same as the static method, but be careful as data is not checked so it could become unpredictable for non-array data.
```php
$someData = ['One', 'Two', 'Three'];
$someDataRs = new ResultSet::($someDataRs);

print_r($someDataRs);
```

```bash
ResultSet\ResultSet Object
(
    [storage:ArrayObject:private] => Array
        (
            [0] => One
            [1] => Two
            [2] => Three
        )

)
```