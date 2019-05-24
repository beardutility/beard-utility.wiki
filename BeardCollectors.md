# BeardCollectors 
It provides a collection of java usefull `Collector`


## collectThenWaitAndStream
Provides a collector usefull when you have to work with a `Stream<CompletableFuture<T>>`. It collect the Stream, join all `Futures`, wait for them to complete, then streams results as a `Stream<OptionalCompletion<T>>` without break your pipeline.

```java
ExecutorService executor = Executors.newFixedThreadPool(5);
IntStream.range(0, 10)
  .mapToObj(i ->  CompletableFuture.supplyAsync(() -> String.valueOf(i), executor)) // Transforms data asynchronously
  .collect(BeardCollectors.collectThenWaitAndStream()) // Collects all the futures, wait for them to complete, then stream results
  .filter(OptionalCompletion::completedNormally) // Handles executions exceptions
  .map(OptionalCompletion::get) 
  .map(Optional::get) // Handles null executions results
  .forEach(System.out::println);
```

