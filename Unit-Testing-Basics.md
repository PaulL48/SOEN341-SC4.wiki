## What is a Unit Test
In the context of AGILE and test driven development, a Unit test is two things (in addition to making sure your code works):
* A definition of behavior: The test programmatically defines what the unit does
* A way to monitor regression: A passing test will fail if a breaking change is made to the unit

## Running Tests Locally
(Once my branch is committed and pulled)
The tests in the project can be run locally for php by typing `phpunit` at the command line

## Basic Form and Example
Given a function which reverse and returns a supplied string `string reverse(string)` here's how to write a unit test for it.
* Initialize an input that you supply to the function
* Initialize an expected output of the function
* Execute the function and store it's output
* Check whether the actual output matches the expected output

In PHP with phpunit this will look exactly like this:<br/>
```php
function reverseTest() {
   $input = "Hello World"; // Initialize input
   $expectedOutput = "dlroW olleH"; // Initialize expected output
   
   $actualOutput = reverse($input); // Execute the function and store it's output

   $this->assertEquals($actualOutput, $expectedOutput); // Check if you get what was expected

   // As a bonus you can check to be sure the input wasn't mutated
   $this->assertEquals($input, "Hello World");
}
```

With more complex classes, this is still the pattern used, except you test each class method individually, and in general a test should be written for every method of an object (Though the goal for Sprint 3 is only 60% coverage)

## Laravel Specifics
In laravel, a large portion of the php code is housed in controller classes which are accessed through routes or api calls. There are facilities to test the controller code provided by laravel:<br/>
To simulate a route being accessed: `$response = $this->call("POST", "/ask", ['title' => 'Hello World?', 'question' => ...])`. The general form is `call(<GET|POST|PUT|...>, <route path>, <optional data to send as request>)`. **Extra note**: Calls to routes that return data should have their response checked. If `/ask` fails to create a question, it should return the http code 400 to indicate the the action failed to process.<br/><br/>
Currently, faking authentication in the tests is something I'm working on and don't have a definite solution, so the value of Auth::user or Auth::id is unable to be controller (But I'm working on it)
