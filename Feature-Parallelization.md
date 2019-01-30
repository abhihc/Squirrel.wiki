**Task Definition**

Single URIs are fetched one after the other in a sequential manner by the worker. Then the analyzer starts analyzing the data for the fetched URI but during this analyzation, the fetching is halted. So, the task is during this analyzation the next URI should be fetched and sent to the analyzer. Basically, the fetching process should run parallelly with analyzing process inside the worker.

**The Approach**

Fetcher fetches a stream of data in the form of triples from the given URI, stores it in an object and returns that object. The analyzer will analyze this fetched data and tries to extract more triples from it. The issue was fetcher fetches the stream of data and sends it to the analyzer, but fetcher is halted until the analyzer completes its functionality. The goal was that there should be no halt in the workflow and both fetcher and analyzer should run parallelly.

The parallel execution or multithreading is performed by a framework called ExecutorService. This framework by default provides a pool of threads to solve the set of tasks. Since all the methods in the fetcher and analyzer return some values a callable interface is used. The callable interface when invoked will always return some value sometime in the future. This return value is stored in an object of type Future. CachedThreadPool is used to create a pool of threads.

![feature_parallelization](https://user-images.githubusercontent.com/38499532/51985527-5b7f1a80-249e-11e9-9be3-98de34558a37.JPG)

Initially, the fetcher fetches the stream of data and that data object is sent to the extractFIles method. The extractFIles method performs the functionality of extracting files from the directory. The visualization of ExecutorService is shown in the figure. There is a single main thread which is running. A single instance of ExecutorService is created. For this instance, a callable method with the name extractFIles is submitted which might return the value sometime in future. In a similar fashion the next two callable methods decompression and analyze are submitted to ExecutorService. All the three methods execute parallelly with the main thread. This is how fetcher and analyzer run parallelly inside the worker.
