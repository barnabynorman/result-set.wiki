### Where

Filters the dataset using where clauses (array of search keys and sought values)

```php
resultSet where(Array clauses)
```

#### Clauses
```php
[
  'fieldNameToSearch' => 'valueSeeking',
  'optionalSecondField' => 'optionalSecondSeekValue'
]
```

#### Example with array type data items

Filter the $coloursRs ResultSet to return a new ResultSet containing results that have name = orchid

```php
$cssColours = [
  0 => [
    'hex'  => '#EE82EE',
    'name' => 'violet',
    'rgb'  => '238,130,238'
  ],
  1 => [
    'hex'  => '#DA70D6',
    'name' => 'orchid',
    'rgb'  => '218,112,214'
  ],
  2 => [
    'hex'  => '#FF00FF',
    'name' => 'fuchsia',
    'rgb'  => '255,0,255'
  ],
  3 => [
    'hex'  => '#FF00FF',
    'name' => 'magenta',
    'rgb'  => '255,0,255'
  ],
];

$cssColoursRs = ResultSet::getInstance($cssColours);

$result = $cssColoursRs->where(['name' => 'orchid']);

print_r($result);
```

```php
ResultSet\ResultSet Object
(
    [storage:ArrayObject:private] => Array
        (
            [0] => Array
                (
                    [hex] => #DA70D6
                    [name] => orchid
                    [rgb] => 218,112,214
                )

        )

)
```

> *Remember, the clauses supplied must be an array or an empty ResultSet is returned*

#### Example with object type data items

Using where() against a ResultSet of objects works the same as if it held array items

```php
$items = [];
$items[] = new GroceryItem([ 'id' => 1,  'name' => 'Orange',      'type_id' => 1, 'colour' => 'orange']);
$items[] = new GroceryItem([ 'id' => 2,  'name' => 'Apple',       'type_id' => 1, 'colour' => 'green']);
$items[] = new GroceryItem([ 'id' => 3,  'name' => 'Pear',        'type_id' => 1, 'colour' => 'green']);
$items[] = new GroceryItem([ 'id' => 4,  'name' => 'Potato',      'type_id' => 2, 'colour' => 'brown']);
$items[] = new GroceryItem([ 'id' => 5,  'name' => 'Pepper',      'type_id' => 2, 'colour' => 'red']);
$items[] = new GroceryItem([ 'id' => 6,  'name' => 'Tomato',      'type_id' => 1, 'colour' => 'red']);
$items[] = new GroceryItem([ 'id' => 7,  'name' => 'Celery',      'type_id' => 2, 'colour' => 'green']);
$items[] = new GroceryItem([ 'id' => 8,  'name' => 'Kipper',      'type_id' => 3, 'colour' => 'yellow']);
$items[] = new GroceryItem([ 'id' => 9,  'name' => 'Baked beans', 'type_id' => 4, 'colour' => 'orange']);
$items[] = new GroceryItem([ 'id' => 10, 'name' => 'Ketchup',     'type_id' => 5, 'colour' => 'red']);
$items[] = new GroceryItem([ 'id' => 11, 'name' => 'Beer',        'type_id' => 6, 'colour' => 'brown']);
$itemsRs = ResultSet::getInstance($items);
```

```php
$result = $itemsRs->where(['id' => 3]);

print_r($result);
```

```php
ResultSet\ResultSet Object
(
    [storage:ArrayObject:private] => Array
        (
            [0] => GroceryItem Object
                (
                    [id] => 3
                    [name] => Pear
                    [typeId] => 1
                    [colour] => green
                )

        )

)
```

```php
$result = $itemsRs->where(['typeId' => 1]);

print_r($result);
```

```php
ResultSet\ResultSet Object
(
    [storage:ArrayObject:private] => Array
        (
            [0] => GroceryItem Object
                (
                    [id] => 1
                    [name] => Orange
                    [typeId] => 1
                    [colour] => orange
                )

            [1] => GroceryItem Object
                (
                    [id] => 2
                    [name] => Apple
                    [typeId] => 1
                    [colour] => green
                )

            [2] => GroceryItem Object
                (
                    [id] => 3
                    [name] => Pear
                    [typeId] => 1
                    [colour] => green
                )

            [3] => GroceryItem Object
                (
                    [id] => 6
                    [name] => Tomato
                    [typeId] => 1
                    [colour] => red
                )

        )

)
```

#### Example with multiple clauses
There are no limits on the number of clauses you can provide

```php
$result = $itemsRs->where([
  'typeId' => 1,
  'colour' => 'green',
]);

print_r($result);
```

```php
ResultSet\ResultSet Object
(
    [storage:ArrayObject:private] => Array
        (
            [0] => GroceryItem Object
                (
                    [id] => 2
                    [name] => Apple
                    [typeId] => 1
                    [colour] => green
                )

            [1] => GroceryItem Object
                (
                    [id] => 3
                    [name] => Pear
                    [typeId] => 1
                    [colour] => green
                )

        )

)
```
