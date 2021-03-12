

## Using containers

Containers are the way for the TestSuite and its tests to share information with each other. A container is an object that can store closures (functions) and strings of data. The container will be shared with every test via the functions ***afterCreation()*** and ***run***. Every there are 4 functions that every Container will implement. Let's explain the functions in the table below.

| Function        | Description           | Returns|
| ------------- |:-------------|:-----|
| ```get(string $key):mixed```| right-aligned | mixed or false|
| ```set(string $key, $value)``` | Store the information stored in ```$value``` with key ```$key``` |   void |
| ```has(string $key): bool``` | Check if information exist stored with ```$key``` | true or false |
| ```forget(string $key)``` | Forget about information stored with ```$key``` |   void |
<br />
Let's see how these functions can be used in your tests. 
<br /><br />
```test```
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

<br />
The snippet above prepares the answers for the test in ```afterCreation()``` and adds them to the container with the key ``` answers```. 

## Access containers from outside tests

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