@. Migrate database

Change methods one_query to one('query', function($q, $this) {}); and by_query to by('query', function($q, $this) {}). 

Change property $adapter to $driver.

