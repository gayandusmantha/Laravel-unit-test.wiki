In Laravel Fremwork Build Considering  Testing. In the larval project root folder there is file exist `phpunit.xml` it contains the file path and testing environment variables and testing database information. If you willing to integrate phpunit in your project you need to configure the `phpunit.xml` file 

Inside the larval test folder there are two separate folder Unit and the Feature 

A unit test is the best option to write very small, isolated portion of your code, but Feature test may test a larger portion of your code. Generally, most of the test may be feature test on your project.

Inside both Feature and Unit Include file ExampleTest.php with a small test function that allow you to test the unit test is working in your project. Execute `PHP artisan test` or `vendor/bin/PHP` command to run the test case.

If you are planning to run tests on your production server some test might be affect to the real data. So that you need to change your `.env` file into `.env.testing` file or your preferred name it can be configured on your `phpunit.xml`. Imagine you have more than one test environment you can execute test using artisan command with the `--env=testing` `--env=staging`



