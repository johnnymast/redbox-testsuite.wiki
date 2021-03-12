

## Using containers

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