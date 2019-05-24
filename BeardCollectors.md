# BeardCollectors 
It provide a collection of java usefull `Collector`


## collectThenWaitAndStream
Provides a collector usefull when you have to work with a `Stream<CompletableFuture<T>>`. It collect the Stream, join all `Futures`, wait for them to complete, then streams results as a `Stream<OptionalCompletion<T>>` without break your pipeline.

```java
ExecutorService executor = Executors.newFixedThreadPool(5);
IntStream.range(0, 10)
  .mapToObj(i ->  CompletableFuture.supplyAsync(() -> String.valueOf(i), executor)) // An asynchronous execution
  .collect(BeardCollectors.collectThenWaitAndStream()) // Collect all the futures, wait for them to complete, then stream results
  .filter(OptionalCompletion::completedNormally) // Handle executions exceptions
  .map(OptionalCompletion::get) 
  .map(Optional::get) // Handle null executions results
  .forEach(System.out::println);
```

