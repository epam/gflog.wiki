# Performance

# Intro
How to measure a logging library performance? It is a good question. Here we are going to make a relative comparison with log4j well-known among java community. We will take one logger configuration for gflog and log4j and see how they perform from 3 different angles: sustained throughput, service latency and memory footprint. We will use log4j garbage-free mode and gflog almost-default configuration. For sanity's sake we will consider only one benchmark case with 5 params message. But you can always check out the [sources](https://github.com/epam/gflog/tree/main/gflog-benchmark/src/main/java/com/epam/deltix/gflog/benchmark) to change, build and run any benchmark, as well as the results to different benchmark cases tested on the same environment (you need to clone wiki and go to benchmark directory).

## Environment

Versions:
* **gflog 3.0.1**
* **log4j 2.14.0** with **disruptor 3.4.2**.

Software/Hardware:
* Java 11 (OpenJDK 11.0.10)
* CentOS 7
* Kernel Boot Parameters: isolcpus=2-7 nohz_full=2-7 rcu_nocbs=2-7
* Intel(R) Xeon(R) CPU E5-2687W v2 @ 3.40GHz (8 cores, HT disabled)
* Samsung SSD 850 (500 GB capacity, 540 MB/sec sequential read, 520 MB/sec sequential write)

Hyper-threading is disabled. 2-7 cpus are isolated from the kernel scheduler. Application threads use thread affinity 
to pin itself to a specific cpu in sequential order (0 -> 2, 1 -> 3, etc). The background thread (gflog's or log4j's) 
is not pinned and allowed to migrate from 0-1 cpus.

The following gflog config is used in all benchmarks:
```xml
<config>
    <appender name="noop" factory="com.epam.deltix.gflog.benchmark.util.NoOpAppenderFactory"/>
    <!-- noop or file (see the value in a chart's bracket)-->
    <appender name="file" factory="com.epam.deltix.gflog.core.appender.FileAppenderFactory" file="${temp-file}">
        <layout template="%d %p '%c' [%t] %m%n"/>
    </appender>
    
    <logger>
        <appender-ref ref="noop"/>
        <!-- or -->
        <appender-ref ref="file"/>
    </logger>
    <service entryEncoding="UTF-8"/>
</config>
```

The basic idea is not to change gflog defaults to provide optimal performance out of the box. 
So only one changed setting is entry encoding. ASCII encoding is default one and a subset of UTF-8 encoding.
It is changed to make a apple-to-apple comparison, though only ASCII characters are used in benchmarks.

The following log4j config is used in benchmarks:
```xml
<Configuration name="Benchmark" status="info">
    <Appenders>
        <Null name="noop">
        </Null>
        <!-- noop or file (see the value in a chart's bracket)-->
        <File name="file" fileName="${sys:temp-file}" immediateFlush="false">
            <PatternLayout pattern="%d %p '%c' [%t] %m%n"/>
        </File>
    </Appenders>
    <Loggers>
        <Root level="INFO">
            <AppenderRef ref="noop"/>
            <!-- or -->
            <AppenderRef ref="file"/>
        </Root>
    </Loggers>
</Configuration>
```

The following log4j system properties are used:
```properties
Log4jContextSelector=org.apache.logging.log4j.core.async.AsyncLoggerContextSelector
AsyncLogger.RingBufferSize=262144
AsyncLogger.WaitStrategy=Yield
log4j2.enable.threadlocals=true
log4j2.enable.direct.encoders=true
```

Here we use the same log4j configuration which is used [here](https://logging.apache.org/log4j/2.x/performance.html).

Benchmark case:
* Logger Name (30 chars): "123456789012345678901234567890"
* Thread Name (23 chars): "12345678901234567890123"
* Log Message (52 chars): "Some array: [string,c,1234567,12345678901234,string]"
* Log Record (122 chars):  "2021-03-30 17:48:43.390 INFO '123456789012345678901234567890' [main] Some array: [string,c,1234567,12345678901234,string]\n"
* Parameterized args (5): string, int, long, char, string

## Throughput
JMH is used to measure sustained throughput:
* Warmup Iterations: 2
* Warmup Interval: 10 sec
* Measurement Iterations: 5
* Measurement Interval: 10 sec
* Forks: 2
* Threads: 1-6
* Affinity: 2-7

<p align="center">
  <img src="https://github.com/epam/gflog/wiki/benchmark-2021-03-23/throughput-noop.svg" width="90%" height="90%"/>
  <img src="https://github.com/epam/gflog/wiki/benchmark-2021-03-23/throughput-file.svg" width="90%" height="90%"/>
</p>

## Latency
The following [code](https://github.com/epam/gflog/blob/main/gflog-benchmark/src/main/java/com/epam/deltix/gflog/benchmark/util/LatencyBenchmarkRunner.java) is used to measure service latency:
* Warmup Duration: 1 min
* Measurement Duration: 3 min
* Thread Interval: 50 us
* Thread Throughput: 10K
* Overall Throughput: 50K
* Threads: 5
* Affinity: 2-6

<p align="center">
  <img src="https://github.com/epam/gflog/wiki/benchmark-2021-03-23/latency-file-99.svg" width="90%" height="90%"/>
  <img src="https://github.com/epam/gflog/wiki/benchmark-2021-03-23/latency-file-9999.svg" width="90%" height="90%"/>
</p>

## Memory
JOL is used to measure memory footprint. JOL does not count off-heap memory and static roots. 
For gflog 10 MB is added to the result. 8 MB is off-heap ring buffer. 2 MB is extra space in reserve.

<p align="center">
  <img src="https://github.com/epam/gflog/wiki/benchmark-2021-03-23/memory-noop.svg" width="90%" height="90%"/>
</p>

## Conclusion

