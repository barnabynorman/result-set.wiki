### WhereIn

Filters the dataset, matching an array of values being sought in the specified field.

```php
resultSet whereIn(String field, Array values)
```

#### Example

Filter the shopping items looking for Pear, Potato or Pepper in each items name field:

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
$result = $itemsRs->whereIn('name', ['Pear', 'Potato', 'Pepper']);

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
                )

            [1] => GroceryItem Object
                (
                    [id] => 4
                    [name] => Potato
                    [typeId] => 2
                )

            [2] => GroceryItem Object
                (
                    [id] => 5
                    [name] => Pepper
                    [typeId] => 2
                )

        )

)
```

> * Note that values can also be a coma separated string, which whereIn() will attempt to explode *

#### Example with coma separated string values

```php
$result = $itemsRs->whereIn('id', '1,3,5');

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
                )

            [1] => GroceryItem Object
                (
                    [id] => 3
                    [name] => Pear
                    [typeId] => 1
                )

            [2] => GroceryItem Object
                (
                    [id] => 5
                    [name] => Pepper
                    [typeId] => 2
                )

        )

)
```
