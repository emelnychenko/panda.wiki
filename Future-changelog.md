@. Migrate database

Change methods one_query to one('query', function($q, $this) {}); and by_query to by('query', function($q, $this) {}). 

Change property $adapter to $driver.

Select methods exhange with select($state, callable $call);

```
(new static)->select('one', function($q) {});
(new static)->select('count', function($q) {});

```

@. Migrate controller.

Change $this->{json, xml, text, html} to $this->response({json, xml, text, html}, []);