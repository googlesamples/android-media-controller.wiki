# Test Suites

<p align="center">
<img width="169" height="300" src="https://github.com/googlesamples/android-media-controller/blob/master/screenshots/ex_test_suite.gif">
</p>

A [`Test Suite`](https://github.com/googlesamples/android-media-controller/blob/master/mediacontroller/src/main/java/com/example/android/mediacontroller/MediaAppTestSuite.kt#L50) is a grouping of a series of tests to validate a specific
use-case for a Media Controller integration. For example a useful test suite
might validate the basic Google Assistant media control functionality and
contain tests like [`Play Test`](https://github.com/googlesamples/android-media-controller/blob/master/mediacontroller/src/main/java/com/example/android/mediacontroller/MediaAppTestingActivity.kt#L594), [`Pause Test`](https://github.com/googlesamples/android-media-controller/blob/master/mediacontroller/src/main/java/com/example/android/mediacontroller/MediaAppTestingActivity.kt#L666), and [`Stop Test`](https://github.com/googlesamples/android-media-controller/blob/master/mediacontroller/src/main/java/com/example/android/mediacontroller/MediaAppTestingActivity.kt#L681). This suite
could then be used by apps intending be controllable by Google Assistant
in-order to validate their Media Controller integration.

## Tests Suite Structure
`Test Suites` are just a list of [`Test`](https://github.com/googlesamples/android-media-controller/blob/6a4f8e621213efae38b450ed774d8b124326024e/mediacontroller/src/main/java/com/example/android/mediacontroller/MediaAppTestDetails.kt#L36-L196) that are logically associated. Each `Test` does
not need any additional association other than it adds to the overall validation
of the suite. A suite's `Test` lists is run sequentially with a 1000ms delay
between each test. This is to assure that none of the Media controller commands
overlap. After a test is run, its logs and final result are stored. Even if a
test results in a failure, the suite will continue to run unless the user cancels
it. Once the full suite is finished, the results are displayed as a
list of tests, status, and logs. This gives the user an overview of the global feature they were testing.     

## Adding a Test Suite

1. The first step is to follow the [`Adding a test`](https://github.com/googlesamples/android-media-controller/wiki/Verification-Tests#adding-a-test) until all of the desired
implementation testing is covered using the `Test` data type. One important
distinction between tests is that some require a [`query`](https://github.com/googlesamples/android-media-controller/blob/master/mediacontroller/src/main/java/com/example/android/mediacontroller/MediaAppTestingActivity.kt#L616) for input. If the tests
you are adding do require a query for input make sure that the 'Require Query' variable is
set to true. This will help the test suite infrastructure determine which tests
need configuration before the suite is ran.
1. Add your test to the MCT Mobile tests using the [`Mobile App`](https://github.com/googlesamples/android-media-controller/blob/master/mediacontroller/src/main/java/com/example/android/mediacontroller/MediaAppTestingActivity.kt#L616) Section of the
Test tutorial.  
1. Verify that each of the tests work individually using the `Tests` page before
adding them to the suite.
1. Construct an array of tests you want in your suite like.
   ```Kotlin
   val basicTestList = arrayOf(
           playTest,
           pauseTest,
           stopTest,
           skipToNextTest,
           skipToPrevTest,
           seekToTest
   )
   ```
1. Construct a test suite Data Structure passing in the name of your suite,
a description of your suite, the list of tests constructed in the previous test,
and the context.
   ```Kotlin
   val basicTestSuite = MediaAppTestSuite("Basic Tests", "Basic media test description.", basicTests, testSuiteResults, applicationContext)
   ```
1. Add the test suite to the test suite list.
   ```Kotlin
   testSuites.add(basicTestSuite)
   ```

You can use the [`basic test suite`](https://github.com/googlesamples/android-media-controller/blob/master/mediacontroller/src/main/java/com/example/android/mediacontroller/MediaAppTestingActivity.kt#L925) as an example of of how to add a test suite.
