@2016-12-15. Migrate routing

# Change default route separator '::' to '@'. 

# Change method 'guard' and group 'guard' association to 'aspect'.

```
$router->aspect('my.aspect', Aspect::class);

$router->group(['aspect' => 'my.aspect']);
```