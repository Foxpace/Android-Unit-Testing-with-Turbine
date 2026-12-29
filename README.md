<p align="center">
  <img src="docs/images/readme/icon.svg" width="132" alt="Testing StateFlow with Turbine icon">
</p>

<h1 align="center">Testing StateFlow with Turbine</h1>

<p align="center">
  Assert the order of ViewModel states in a coroutine test.
</p>

<p align="center">
  <img alt="Android API 24+" src="https://img.shields.io/badge/Android-API%2024%2B-26885E?logo=android&amp;logoColor=white">
  <img alt="Language Kotlin" src="https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&amp;logoColor=white">
  <img alt="Tests Turbine" src="https://img.shields.io/badge/Tests-Turbine-02789A">
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-228363"></a>
</p>

## The idea

A ViewModel can start and finish in the same state. Checking its final value alone would miss both the loading indicator and the result. The tests subscribe before sending `OnLaunch` and use Turbine’s `awaitItem()` to check every emission.

## Run the tests

Install Android SDK Platform 34. The tests run on the JVM without a device.

```sh
sh gradlew :app:testDebugUnitTest
```

Follow the sequence the tests expect from the mocked computation.

```text
Waiting → Running → Finished("Result") → Waiting
```

Compare the single-flow test with the two receivers created by `testIn(backgroundScope)`. Each receiver checks the full sequence independently.

## Where to look

- [ExampleUnitTest.kt](app/src/test/java/com/tomasrepcik/turbineexample/ExampleUnitTest.kt) sets up the test dispatcher, stubs the computation, and checks emissions.
- [ExampleViewModel.kt](app/src/main/java/com/tomasrepcik/turbineexample/vm/ExampleViewModel.kt) handles the launch event and updates the flows.

[Read the original tutorial](https://medium.com/p/ea9bae7e811a)
