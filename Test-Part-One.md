Arrays are the most fundamental data structure in computer science. An array is a bounded row of labelled containers, starting at 0, where you can quickly insert, remove or look up items based on their index within the array. 

## Task Description - Return the products of an array as an array

Given an array of _natural numbers_, generate an array containing the product of all other elements within the array.

* A _natural number_, sometimes called a _whole number_ is a positive integer; in this case not including zero. 

Examples:
* for the array [3, 2, 7] the expected return array would be [14, 21, 6].
* for the array [2, 1, 4] the expected return array would be [5, 8, 4].

## Instructions

Within the repo there are three folders of interest for this task.
* src - Contains a skeleton class (`ArrayProductGenerator.php`) which you will need to implement to complete this task.
* tests - Contains three unit tests and a batch file (`runTests.bat`) which can be used to run the unit tests on a Windows-based computer.
* tools - Contains PHPUnit 8.0.4 which is a PHP unit test framework. 

1. You are **not** to make any changes to the unit tests.
1. Implement your solution in the `ArrayProductGenerator.php` class.
1. Run the unit tests by using the `runTests.bat` file located in the `/tests` folder.
1. Once your unit tests are all passing, commit your changes and push the `ArrayProductGenerator.php` in to your cloned repo.
1. Try to find the most computationally efficient implementation possible. 

On a Linux or Mac OS based machine you can run the tests using the following command from terminal: `php ..\tools\phpunit-8.0.4.phar --verbose ProductOfArrayShould`.

