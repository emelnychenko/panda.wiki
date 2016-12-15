@2016-12-15. Migrate routing

Change default route separator '::' to '@'. 
Change method guard and group guard association to 'aspect'.

```
$router->group(['aspect' => Aspect::class]);
```