

## Using containers

Containers are the way for the TestSuite and its tests to share information with each other. A container is an object that can store closures (functions) and strings of data. The container will be shared with every test via the functions ***afterCreation()*** and ***run***. 

Every there are 4 functions that every Container will implement. 

| Function        | Description           | Cool  |
| ------------- |:-------------:| -----:|
| get(string $key)      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |


## Creating custom containers

```php
interface ContainerInterface
{
    public function has(string $key): bool;
    
    public function get(string $key);
    
    public function set(string $key, $value);
    
    public function forget(string $key);
}
```

The default container only stores the information for as long as the TestSuite is active. 