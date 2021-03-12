

## Using containers

Containers are the way for the TestSuite and its tests to share information with each other. A container is an object that can store closures (functions) and strings of data. The container will be shared with every test via the functions ***afterCreation()*** and ***run***. Every there are 4 functions that every Container will implement. Let's explain the functions in the table below.

| Function        | Description           | Returns|
| ------------- |:-------------|:-----|
| ```get(string $key):mixed```| right-aligned | mixed or false|
| ```set(string $key, $value)``` | Store the information stored in ```$value``` with key ```$key``` |   void |
| ```has(string $key): bool``` | Check if information exist stored with ```$key``` | true or false |
| ```forget(string $key)``` | Forget about information stored with ```$key``` |   void |

Let's see how these functions can be used in your tests. I will cut the code short and focus on the run function in this test.


```php

    /**
     * Demo function show how values are passed.
     *
     * @param string $word Word to echo.
     *
     * @return void
     */
    protected function say(string $word)
    {
        echo $word."\n";
    }

    /**
     * Run the test.
     *
     * @param ContainerInterface $container The storage container for the TestSuite.
     *
     * @return bool
     */
    public function run(ContainerInterface $container)
    {
        if ($container->has('words')) {
            $words = $container->get('words');
            
            foreach ($words as $word) {
                $this->say($word);
            }
        }
        
        return true;
    }
```


```php

/**
 * Create a test suite and attach the test.
 */
$suite = new TestSuite();
$suite->attach($testInstance);

$suite->getContainer()->set('words', ["Hello", "2021", "How", "Are", "You?"]);

$suite->run();
```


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