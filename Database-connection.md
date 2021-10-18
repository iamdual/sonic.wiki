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

In this example, a default PDO and a default Redis configuration values were set. Configuration values are trying to get from environment file first, otherwise the default values is using.