

## Using containers

Containers are the way for the TestSuite and its tests to share information. A container is an object that can store closures (functions) and strings of data. The container will be shared with every test via the functions ***afterCreation()*** and ***run***. Every there are 4 functions that every Container will implement. Let's explain the functions in the table below.

| Function        | Description           | Returns|
| ------------- |:-------------|:-----|
| ```get(string $key):mixed```| Return the information stored with key ```$key``` | mixed or false|
| ```set(string $key, $value)``` | Store the information stored in ```$value``` with key ```$key``` |   void |
| ```has(string $key): bool``` | Check if information exist stored with ```$key``` | true or false |
| ```forget(string $key)``` | Forget about information stored with ```$key``` |   void |


### Let's see that in action
Let's see how these functions can be used in your tests. 

```php

    /**
     * Demo function for answering demo questions.
     *
     * @param bool $correct For demo only if the answer is true mark correct.
     *
     * @return void
     */
    protected function checkAnswer(bool $correct)
    {
        if ($correct) {
            $this->score->increment(1);
        }
    }

    /**
     * Demo function show how values are passed.
     *
     * @param string $word Word to echo.
     *
     * @return void
     */
    protected function afterCreation(ContainerInterface $container)
    {
        $container->set('answers', [true, true, false]);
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
        foreach ($container->get('answers') as $answer) {
            $this->checkAnswer($answer);
        }
    }

```
<p>
The snippet above prepares the answers for the test in function ```afterCreation``` and adds them to the container with the key ```answers```. Then when the ```run``` function is called it reads the values and uses them in the test.
 
</p>

### Access containers from outside tests

The container for your tests suite can also be accessed from outside your tests. If you look at the example below we set my name to the key ```name`` so that the container or tests inside can access this value.

```php
$suite = new TestSuite();
$suite->getContainer()->set('name', 'Johnny Mast');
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