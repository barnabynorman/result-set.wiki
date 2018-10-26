### With Composer
```bash
$ composer require barnabynorman/result-set
```

```json
{
    "require": {
        "barnabynorman/result-set": "^1.00"
    }
}
```

```php
<?php
require 'vendor/autoload.php';

use ResultSet\ResultSet;

$rs = new ResultSet(['one', 'two', 'three']);
print_r($rs->first());
```

### Without Composer
But it's so simple with [composer!](https://getcomposer.org/) Download the ResultSet latest release and put the contents of the ZIP archive into a directory in your project. Then require the file ResultSet.php.

```php
<?php
require 'path/to/ResultSet.php';

use ResultSet\ResultSet;

$rs = new ResultSet(['one', 'two', 'three']);
print_r($rs->first());
```
