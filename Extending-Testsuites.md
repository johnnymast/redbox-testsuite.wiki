
If you want to customize your TestSuite you can choose to extend the ```Redbox\Testsuite\TestSuite```. For your comfort, the ```Redbox\Testsuite\TestSuite``` has two convenient methods that you can overwrite in your own class.

```php
public function beforeTest();
```
You will set the ```$minscore``` property to the minimum amount of points that can be scored in this test. Often this will just be 0 when all answers were incorrect.

```php
public function afterTest();
```
You will set ```$maxscore``` property to the maximum amount of points that can be scored in this test. As the name suggests this indicates the ceiling of the number of points to score for this test. The ```$maxscore``` property will also be used to calculate the score percentage for the test.

```php
public function run(ContainerInterface $container);
```
