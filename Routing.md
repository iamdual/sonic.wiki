In the routing system, we specify the request path, method and the middleware we want from `app/Config/routes.php` file. 

An example route config:
```php
return static function (RouteCollector $routing) {
    $routing->route('/', [Main::class, 'index']);

    $routing->group('/book', function () use ($routing) {
        $routing->get('', [BookMain::class, 'index']);
        $routing->get('/details/([0-9]+)', [Details::class, 'index']);
        $routing->post('/([0-9]+)', [Actions::class, 'add']);
        $routing->delete('/([0-9]+)', [Actions::class, 'delete'], middleware: [Authenticate::class]);
    });
};
```
_Please note that, route grouping is doesn't support more than one level nesting._

In the above example, the routes matches and produces like that:

| Path            | Handler           | Method | Middleware   |
|-----------------|-------------------|--------|--------------|
| /               | Main->index()     | _Any_  |              |
| /book           | BookMain->index() | GET    |              |
| /book/details/2 | Details->index()  | GET    |              |
| /book/2         | Actions->add()    | POST   |              |
| /book/2         | Actions->delete() | DELETE | Authenticate |
