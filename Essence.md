# Readable
Current instance create special for initial write method and read-only data container. And current class using in bigger part of classes.

## Abstract
* ``get($key, $default = null) : mixed`` - get data from ``$shared`` container;
* ``only($keys, $fill = null) : array`` - get array of values from container;
* ``except($keys) : array`` - get array data from container and ignore ``$keys``;
* ``exists($keys) : boolean`` - verify if all ``$keys`` exist in container;
* ``has($key) : boolean`` - check if single ``$key`` exist in container;
* ``data() : array`` - get whole container;

## Native

* ``__construct($shared = null)`` - create container with ``$shared`` data;
* ``static factory($shared = null)`` - factory method if __construct;

## Example
```
$person = \Panda\Essence\Readable::factory([
    'name' => 'foo',
    'age'  => -1
]);

# 'foo'
$person->name;

# 'foo'
$person->get('name');

# false
$person->has('email'); 

# ['name' => 'foo', 'email' => 'u@mail.com']
$person->only([
    'name', 'email'
], [
    null, 'u@mail.com'
]);  

# ['age' => -1]
$person->except('name'); 

# true
$person->exists(['name', 'age']);

# ['name' => 'foo', 'age' => -1]
$person->data();
```