
If you want to customize your TestSuite you can choose to extend the ```Redbox\Testsuite\TestSuite```. For your comfort, the ```Redbox\Testsuite\TestSuite``` has two convenient methods that you can overwrite in your own class.

```php
public function beforeTest();
```
The ```$beforeTest``` method will be called from the ```run``` method before every test in the suite.

```php
public function afterTest();
```
The ```$beforeTest``` method will be called from the ```run``` method after every test in the suite.
