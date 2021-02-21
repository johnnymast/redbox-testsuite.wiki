First things first before we start. Think of a TestSuite as a collection of tests that will be run one by one and make up a score after the TestSuite has run. Every test within the TestSuite is responsible for the test scores (and optional motivations for the score).

Every TestSuite you create will extend the ***Redbox\Testsuite\TestSuite*** base class. The TestSuite class uses the Observer pattern ([more information here](https://designpatternsphp.readthedocs.io/en/latest/Behavioral/Observer/README.html)) that allows you to add (or detach) tests to your test suite.

## Create your first TestSuite

```php
use Redbox\Testsuite\Interfaces\ContainerInterface;
use Redbox\Testsuite\TestSuite;
use Redbox\Testsuite\TestCase;

$suite = new TestSuite();
```

Your first TestSuite is now created. But a TestSuite is nothing without any tests. So let's dive into the creation of your first test.

While the TestSuite class provides the most basic functionally for your testing needs there might be situations where you want to extend the functionality of it. The TestSuite class is designed to be used as a standalone class but also as a base class for your own custom testing suites.



### Create and Attach your first test

Every test is will have to extend the Abstract class ***Redbox\Testsuite\TestCase***. This abstract class requires you to add 3 methods to your instance of the class.

```php
public function minScore();
```
The ***minScore()*** will require you to return the minimum amount of points that can be scored in this test. Often this will just be 0 because all answers were incorrect.

```php
public function maxScore();
```
The ***maxScore()*** will require you to return the maximum amount of points that can be scored in this test. As the name suggests this indicates the ceiling of the number of points to score for this test. The value returned by ***maxScore()*** will also be used to calculate the score percentage for the test.

```php
public function run(ContainerInterface $container);
```

This function will be called by the TestSuite to start running the tests. Run will have one parameter, the ***$container** parameter is passed from the TestSuite down to the test. The test container can be used to share data between tests and the TestSuite.

### Your first Test

Below is a barebones test that will not do anything yet. 

```PHP

/**
 * Class DemoTest
 */
class DemoTest extends TestCase
{
    
    /**
     * Required function for tests indicating
     * the minimal score for this test.
     *
     * @return int
     */
    public function minScore(): int
    {
        return 0;
    }
    
    /**
     * Required function for tests indicating
     * the maximum score for this test.
     *
     * @return int
     */
    public function maxScore(): int
    {
        return 10;
    }
       
    /**
     * Run the test.
     *
     * @param ContainerInterface $container The storage container for the TestSuite.
     *
     * @return void
     */
    public function run(ContainerInterface $container)
    {
         // Nothing here yet
    }
}
```

Let's start by writing out the first functional test and attach it to the TestSuite. The test below will have an extra function called ***checkAnswer*** that will increase the score by 1 if the passed parameter ***$correct*** was true or does nothing if ***$correct*** was false.

(This is single.php from the examples folder)

```php

/**
 * Single.php
 *
 * This file demonstrate how to add a test to the test suite
 * and run the test.
 *
 * PHP version 7.4
 *
 * @category Examples
 * @package  RedboxTestSuite
 * @author   Johnny Mast <mastjohnny@gmail.com>
 * @license  https://opensource.org/licenses/MIT MIT
 * @link     https://github.com/johnnymast/redbox-testsuite
 * @since    GIT:1.0
 */

require __DIR__.'/../vendor/autoload.php';

use Redbox\Testsuite\Interfaces\ContainerInterface;
use Redbox\Testsuite\TestSuite;
use Redbox\Testsuite\TestCase;

/**
 * Class SingleTest
 */
class SingleTestCase extends TestCase
{
    
    /**
     * Required function for tests indicating
     * the minimal score for this test.
     *
     * @return int
     */
    public function minScore(): int
    {
        return 0;
    }
    
    /**
     * Required function for tests indicating
     * the maximum score for this test.
     *
     * @return int
     */
    public function maxScore(): int
    {
        return 4;
    }
    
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
     * Run the test.
     *
     * @param ContainerInterface $container The storage container for the TestSuite.
     *
     * @return void
     */
    public function run(ContainerInterface $container)
    {
        $this->checkAnswer(true);
        $this->checkAnswer(true);
        $this->checkAnswer(false);
    }
}

/**
 * Instantiate the test.
 */
$test = new SingleTestCase();

/**
 * Create a test suite and attach the test.
 */
$suite = new TestSuite();
$suite->attach($test)
    ->run();

/**
 * Score should be
 *
 * Test score: 2
 *   - Answer 1 correct: true
 *   - Answer 2 correct: true
 *   - Answer 3 correct: false
 * ===================+
 * Total suite score 2
 */


echo "Total suite score: ".$suite->getScore()."\n";
echo "Percentage complete: ".$test->score->percentage()."%\n";
```

### Methods of attaching tests to the test suite

Every test suite uses the Observer pattern ([more information here](https://designpatternsphp.readthedocs.io/en/latest/Behavioral/Observer/README.html)) to allow you to attach (or detach) tests to your test suite.


Single test:
```php
$suite->attach($test);
```

Multiple tests:

```php
$suite->attach([$test1, $test2);
```

Tests by class name:

```php
$suite->attach(Test1::class);
```

or a mix between both above methods

```php
$suite->attach([Test1::class, $test2]);
```


```php
<?php

/**
 * Single.php
 *
 * This file demonstrate how to add a test to the test suite
 * and run the test.
 *
 * PHP version 7.4
 *
 * @category Examples
 * @package  RedboxTestSuite
 * @author   Johnny Mast <mastjohnny@gmail.com>
 * @license  https://opensource.org/licenses/MIT MIT
 * @link     https://github.com/johnnymast/redbox-testsuite
 * @since    GIT:1.0
 */

require __DIR__.'/../vendor/autoload.php';

use Redbox\Testsuite\Interfaces\ContainerInterface;
use Redbox\Testsuite\TestSuite;
use Redbox\Testsuite\TestCase;

/**
 * Class SingleTest
 */
class SingleTestCase extends TestCase
{
    
    /**
     * Required function for tests indicating
     * the minimal score for this test.
     *
     * @return int
     */
    public function minScore(): int
    {
        return 0;
    }
    
    /**
     * Required function for tests indicating
     * the maximum score for this test.
     *
     * @return int
     */
    public function maxScore(): int
    {
        return 4;
    }
    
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
     * Run the test.
     *
     * @param ContainerInterface $container The storage container for the TestSuite.
     *
     * @return void
     */
    public function run(ContainerInterface $container)
    {
        $this->checkAnswer(true);
        $this->checkAnswer(true);
        $this->checkAnswer(false);
    }
}

/**
 * Instantiate the test.
 */
$test = new SingleTestCase();

/**
 * Create a test suite and attach the test.
 */
$suite = new TestSuite();
$suite->attach($test)
    ->run();

/**
 * Score should be
 *
 * Test score: 2
 *   - Answer 1 correct: true
 *   - Answer 2 correct: true
 *   - Answer 3 correct: false
 * ===================+
 * Total suite score 2
 */


echo "Total suite score: ".$suite->getScore()."\n";
echo "Percentage complete: ".$test->score->percentage()."%\n";

```

