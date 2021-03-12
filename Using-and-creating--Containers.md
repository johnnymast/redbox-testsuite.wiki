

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

```test```

<p>
The snippet above prepares the answers for the test in function ```afterCreation()``` and adds them to the container with the key ```answers```. Then when the ```run``` function is called it reads the values and uses them in the test.
 
</p>

### Access containers from outside tests

The container for your tests suite can also be accessed from outside your tests. If you look at the example below we set my name to the key ```name``` so that the container or tests inside can access this value.

```php
$suite = new TestSuite();
$suite->getContainer()->set('name', 'Johnny Mast');
```

## Creating custom containers

All containers must implement the ContainerInterface to make sure that they are compatible with Redbox-Testsuite. Let's take a look at the interface
you will have to implement.

```php
interface ContainerInterface
{
    public function has(string $key): bool; 
    public function get(string $key); 
    public function set(string $key, $value);
    public function forget(string $key);
}
```

Let's implement these 4 functions in a custom container that we will call ```SessionContainer```. This ```SessionContainer``` class store the keys and values in the session.


```php
<?php

use Redbox\Testsuite\Interfaces\ContainerInterface;
use Redbox\Testsuite\TestSuite;
use Redbox\Testsuite\TestCase;

class SessionContainer implements ContainerInterface
{
    /**
     * SessionContainer constructor.
     */
    public function __construct()
    {
        if (session_status() !== PHP_SESSION_ACTIVE) {
            session_start();
        }
    }

    /**
     * Check to see if any information has been stored in the
     * container using the provided key.
     *
     * @param string $key The identification key.
     *
     * @return bool
     */
    public function has(string $key): bool
    {
        return (isset($_SESSION[$key]) == true);
    }

    /**
     * Return a value from the container with a key.
     *
     * @param string $key The identification key.
     *
     * @return mixed|bool
     */
    public function get(string $key)
    {
        if ($this->has($key) == true) {
            return $_SESSION[$key];
        }
    }

    /**
     * Store a value in the container indicated by this key.
     *
     * @param string $key   The identification key.
     * @param mixed  $value The value for the $key.
     *
     * @return void
     */
    public function set(string $key, $value)
    {
        $_SESSION[$key] = $value;
    }

    /**
     * Forget a value in the container by this key.
     *
     * @param string $key The key to forget.
     *
     * @return void
     */
    public function forget(string $key)
    {
        if ($this->has($key)) {
            unset($_SESSION[$key]);
        }
    }
}

/**
 * This demo uses our custom container.
 */
class TestClass extends TestCase {

    /**
     * Tell the TesCase what the
     * min reachable score is.
     *
     * @var int
     */
    protected int $minscore = 0;

    /**
     * Tell the TesCase what the
     * max reachable score is.
     *
     * @var int
     */
    protected int $maxscore = 10;

    /**
     * Run the test.
     *
     * @param ContainerInterface $container The storage container for the TestSuite.
     *
     * @return void
     */
    public function run(ContainerInterface $container)
    {
        echo "Your name is: ".$container->get('name');
    }
}



$container = new SessionContainer();
$container->set('name', 'Johnny Mast');

$suite = new TestSuite();
$suite->setContainer($container)
    ->attach(TestClass::class)
    ->run();

echo "\n";
print_r($_SESSION);
```

The above example will output.

```
Your name is: Johnny Mast
Array
(
    [name] => Johnny Mast
)
```