First things first before we start. A TestSuite is a collection of tests that will be run one by one and make up a score after all tests have run. Every test within the TestSuite is responsible for the test scores (and optional motivations for the score).

Every TestSuite you create will extend the ```Redbox\Testsuite\TestSuite``` base class. The TestSuite class uses the Observer pattern ([more info](https://designpatternsphp.readthedocs.io/en/latest/Behavioral/Observer/README.html)) that allows you to add (or detach) tests on your TestSuite.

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

Every test will have to extend the Abstract class ```Redbox\Testsuite\TestCase```. This abstract class requires you to add 2 properties and 1 method to your instance of the class.

```php
protected int $minscore = 0;
```
You will set the ```$minscore``` property to the minimum amount of points that can be scored in this test. Often this will just be 0 when all answers were incorrect.

```php
protected int $maxscore = 0;
```
You will set ```$maxscore``` property to the maximum amount of points that can be scored in this test. As the name suggests this indicates the ceiling of the number of points to score for this test. The ```$maxscore``` property will also be used to calculate the score percentage for the test.

```php
public function run(ContainerInterface $container);
```

This function will be called by the TestSuite to start running the tests. Run will have one parameter, the ```$container``` parameter is passed from the TestSuite down to the test. The test container can be used to share data between tests and the TestSuite.

### Your first Test

Below is a barebones test that will not do anything yet. 

```php

/**
 * Class EmptyTest.
 */
class EmptyTest extends TestCase
{

    /**
     * Tell the TestCase what the
     * min reachable score is.
     *
     * @var int
     */
    protected int $minscore = 0;

    /**
     * Tell the TestCase what the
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
        // Nothing here yet
    }
}
``` 

Let's start by writing out the first functional test and attach it to the TestSuite. The test below will have an extra function called ```checkAnswer()``` that will increase the score by 1 if the passed parameter ```$correct``` was true or does nothing if ```$correct``` was false.

_(This is SingleTestCase.php from the examples folder)_

```php
<?php

/**
 * SingleTestCase.php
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
 * Class SingleTestCase
 */
class SingleTestCase extends TestCase
{

    /**
     * Tell the TestCase what the
     * min reachable score is.
     *
     * @var int
     */
    protected int $minscore = 0;

    /**
     * Tell the TestCase what the
     * max reachable score is.
     *
     * @var int
     */
    protected int $maxscore = 4;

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

This will output

```bash
Total suite score: 2
Percentage complete: 50%
```

### Attach your test to your TestSuite

In the above example, you see how we ```attach``` an instance of ```SingleTestCase``` to the TestSuite, and then we run the TestSuite. There are multiple ways of attaching tests to your TestSuite, let's go over them.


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

### Detaching tests from your test suite

The Observer design pattern comes with a detach function as well ([more info](https://designpatternsphp.readthedocs.io/en/latest/Behavioral/Observer/README.html)). 

Unlike ```attach``` which offers broad functionality for attaching multiple tests the ```detach``` function only allows for the detaching of a single test (this might change later). 

Detach a test:
```php
$suite->detach($test);
```

### Getting the results

The TestSuite has a function that allows you to get all the answers from the test. This function is called ```getAnswers()```. This function returns an array of answers and motivations given in tests. 

_See Result.php in the examples for more information

```php
print_r($suite->getAnswers());
```

will output

```
Array
(
    [RealTest_0] => Array
        (
            [0] => Array
                (
                    [score] => 1
                    [increment] => 0
                    [motivation] => You are right 5+5=10
                    [answer] => 10
                )

            [1] => Array
                (
                    [score] => 1
                    [increment] => 1
                    [motivation] => You are right this script is created in php.
                    [answer] => yes
                )

        )

)
```
_Out from Result.php in the examples directory._