@2016-12-15. Migrate routing

Change default route separator '::' to '@'. 

Change method 'guard' and group 'guard' association to 'aspect'.

```
$router->aspect('my.aspect', Aspect::class);

$router->group(['aspect' => 'my.aspect']);
```

Change skip route functionality. Replace 'return $this->next();' 'return;'

```
return $this->next(); # this

return; # void
```

@2016-12-15. Migrate database

Change methods 'one_query' to 'one' and 'by_query' to 'by'. 

```
static::one('query', function($q, $this) {
    //
});

static::by('query', function($q, $this) {
    //
});
```

Change property $adapter to $driver.

Select methods exhange with select($state, callable $call);

```
(new static)->select('one', function($q) {});
(new static)->select('count', function($q) {});
```

Change config association from 'adapter' to 'driver'

Remove 'Class::factory()' static method. User '(new static)'

```
(new static)->query(function() {
    //
});
```

@2016-12-15. Migrate controller

Create alias for redirect 'goto'. 

Change $this->{json, xml, text, html} to $this->response({json, xml, text, html}, []);
Methods $this->json(), $this->xml(), $this->text(), $this->html() removed.

@2016-12-15. Form controller

Rename 'requested' to 'apply' method. 

