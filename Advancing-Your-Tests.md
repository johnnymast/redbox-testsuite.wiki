If you understand the basics as described on this page [Create your first TestSuite](https://github.com/johnnymast/redbox-testsuite/wiki/Create-your-first-TestSuite) you advance further.

### Preparing your tests

The ***Redbox\Testsuite\TestCase*** has one overwritable function called ***afterCreation()***

If you need a little bit or more control you can overwrite the afterCreation() and afterTest() methods. These will allow you to massage information before or after every single test,