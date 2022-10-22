### Creating Test
Create test using artisan command  `php artisan make:test`  with the Test name
ex: `php artisan make: test HomeControllerTest`  this file will be created in the test/feature folder as a feature test 

 
`php artisan make: test HomeControllerTest`  // Created as default feature test 

`php artisan make: test HomeControllerTest. --unit`. // Created unit test 

`php artisan make: test HomeControllerTest --pest `.  // Priest is test framework focus on simplicity in unit test

`php artisan make: test HomeControllerTest --unit --pest`


### Running Test
 You can run your test using  

`./vendor/bin/phpunit` or
`php artisan test`

 Can pass arguments also 
 `php artisan test --testsuite=Feature --stop-on-failure`