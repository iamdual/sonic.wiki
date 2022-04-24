PDO and Redis is the only supported interfaces on the Sonic. PDO can be used for PostgreSQL, MySQL, Oracle, SQL Server and SQLite. Databases can be configured from `app/Config/database.php` file.

```php
return [
    'pdo.default' => [
        'pdo_dsn' => getenv('DB_PDO_DSN') ?:
            'pgsql:host=localhost;port=5432;dbname=sonic;user=dual;password=1234',
        'username' => getenv('DB_USERNAME') ?: null,
        'password' => getenv('DB_PASSWORD') ?: null,
    ],
    'redis.default' => [
        'address' => getenv('REDIS_ADDRESS') ?: '127.0.0.1',
        'port' => getenv('REDIS_PORT') ?: '6379',
    ]
];
```

In the example above, a default PDO and a default Redis configuration values were set, and the configuration values are trying to get from environment file first, otherwise the default values are using.

On a handler, we can access the PDO instance like this:
```php
$db = \Sonic\Database\PDO::getInstance();
echo $db->query("SELECT current_database()")->fetchColumn(0);
```

We can also set multiple database configuration options by naming the configurations.
```php
return [
    'pdo.mars' => [
        'pdo_dsn' => 'pgsql:dbname=mars;user=dual;password=1234'
    ],
    'pdo.mercury' => [
        'pdo_dsn' => 'pgsql:dbname=mercury;user=dual;password=1234'
    ],
];
```

To switch PDO instances by the configuration options, pass the name to the `getInstance()`:
```php
$db = \Sonic\Database\PDO::getInstance("mercury");
echo $db->query("SELECT current_database()")->fetchColumn(0);
```

It also works with Redis instances:
```php
$redis = \Sonic\Database\Redis::getInstance("mercury");
$redis->set("foo", "bar");
echo $redis->get("foo");
```