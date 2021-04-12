# Performance

# Intro
How to measure a logging library performance? It is a good question. 
Here we are going to make a relative comparison with log4j well-known among java community. 
We will take one logger configuration for gflog and log4j and see how they perform from 3 different angles: 
sustained throughput, service latency and memory footprint. 
We will use log4j async garbage-free mode and gflog almost-default configuration. 
For sanity's sake we will consider only one benchmark case with 5 params message. 
But you can always check out the [sources](https://github.com/epam/gflog/tree/main/gflog-benchmark/src/main/java/com/epam/deltix/gflog/benchmark) to change, 
build and run any benchmark, as well as the results to different benchmark cases tested on the same environment 
(you need to clone wiki repo and go to benchmark directory).

## Environment

Software/Hardware:
* Java 11 (OpenJDK 11.0.10)
* CentOS 7
* Kernel Boot Parameters: isolcpus=2-7 nohz_full=2-7 rcu_nocbs=2-7
* Intel(R) Xeon(R) CPU E5-2687W v2 @ 3.40GHz (8 cores, HT disabled)
* Samsung SSD 850 (500 GB capacity, 540 MB/sec sequential read, 520 MB/sec sequential write)

Hyper-threading is disabled. 2-7 cpus are isolated from the kernel scheduler. Application threads use thread affinity 
to pin themselves to a specific cpu in sequential order (0 -> 2, 1 -> 3, etc). The background logger threads
are not pinned and allowed to migrate from 0-1 cpus.

## Configuration

Versions:
* **gflog 3.0.1**
* **log4j 2.14.0, disruptor 3.4.2**.

**gflog config:**
```xml
<config>
    <appender name="noop" factory="com.epam.deltix.gflog.benchmark.util.NoOpAppenderFactory"/>
    <!-- noop or file (see the value in chart's brackets)-->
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
It is changed to make an apple-to-apple comparison, though only ASCII characters are used in benchmarks.

**log4j config:**
```xml
<Configuration name="Benchmark" status="info">
    <Appenders>
        <Null name="noop">
        </Null>
        <!-- noop or file (see the value in chart's brackets)-->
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

**log4j system properties:**
```properties
Log4jContextSelector=org.apache.logging.log4j.core.async.AsyncLoggerContextSelector
AsyncLogger.RingBufferSize=262144
AsyncLogger.WaitStrategy=Yield
log4j2.enable.threadlocals=true
log4j2.enable.direct.encoders=true
```

The same log4j configuration is used as [here](https://logging.apache.org/log4j/2.x/performance.html).

Benchmark parameters:
* Logger Name (30 chars): "123456789012345678901234567890"
* Thread Name (23 chars): "12345678901234567890123"
* Log Message (52 chars): "Some array: [string,c,1234567,12345678901234,string]"
* Log Record (122 chars):  "2021-03-30 17:48:43.390 INFO '123456789012345678901234567890' [main] Some array: [string,c,1234567,12345678901234,string]\n"
* Log Message Params (5): string, int, long, char, string

## Throughput
Java Microbenchmark Harness ([JMH](https://openjdk.java.net/projects/code-tools/jmh/)) library is used to measure sustained throughput:
* Warmup Iterations: 2
* Warmup Interval: 10 sec
* Measurement Iterations: 5
* Measurement Interval: 10 sec
* Forks: 3
* Threads: 1-6
* Affinity: 2-7

A no-operation (noop) appender is used to measure the max achievable sustained throughput. 
Log records are formatted and passed to the background thread, but the appender does nothing.

A file appender is used to measure the sustained throughput when logging to a file.

<p align="center">
  <img src="https://github.com/epam/gflog/wiki/benchmarks-2021-04-08/throughput-noop.svg" width="90%" height="90%"/>
  <img src="https://github.com/epam/gflog/wiki/benchmarks-2021-04-08/throughput-file.svg" width="90%" height="90%"/>
</p>

Disk write throughput utilization from the declared (520 MB/s):
 * gflog - **71.55%** - (3.05 * 122 / 520)
 * log4j - **29.56%** - (1.26 * 122 / 520)

## Latency
The following [code](https://github.com/epam/gflog/blob/main/gflog-benchmark/src/main/java/com/epam/deltix/gflog/benchmark/util/LatencyBenchmarkRunner.java) is used to measure service latency:
* Warmup Duration: 1 min
* Measurement Duration: 3 min
* Thread Interval: 50 us
* Thread Throughput: 10K
* Overall Throughput: 50K
* Threads: 5
* Affinity: 2-6

A file appender is used to measure the service latency. The duration (3 min) is split into intervals (50 us per a thread)
at which a message is logged. An application thread catches up instantly if the next point is missed. 
Note that it might cause a batch of messages to be logged at once on a context switch. 

**baseline** is an empty method and represents the overhead of the harness which runs latency benchmarks.

**timestamp** is System.currentTimeMillis() and represents the cost of getting the current time within the harness.

<p align="center">
  <img src="https://github.com/epam/gflog/wiki/benchmarks-2021-04-08/latency-file-99.svg" width="90%" height="90%"/>
  <img src="https://github.com/epam/gflog/wiki/benchmarks-2021-04-08/latency-file-9999.svg" width="90%" height="90%"/>
  <img src="https://github.com/epam/gflog/wiki/benchmarks-2021-04-08/latency-file-999999.svg" width="90%" height="90%"/>
</p>

## Memory
Java Object Layout ([JOL](https://openjdk.java.net/projects/code-tools/jol/)) library is used to measure memory footprint.
It is run to traverse object reachability graph from a logger instance after logging a message "Hello there!" 
(marked as 0) and after logging 1M/10M/100M messages (marked as 1M/10M/100M) with the following random distribution:

* 50% - a message with the length from 0 to 100
* 20% - a message with the length from 0 to 200
* 10% - a message with the length from 0 to 300
* 10% - a message with the length from 0 to 400
* 9%  - a message with the length from 0 to 500
* 1%  - a message with the length from 0 to 1000

**gflog top 5 (java 11 / 0 - "Hello world!")**

| **Instances**  |  **Footprint/Instances (bytes)** |  **Footprint (bytes)** | **Type**
| ----------     |  -------------------------       | ------------------     | ----------------------------
| 3542           |                          198     |             704416     |   byte[]
| 3418           |                           24     |              82032     |   java.lang.String
| 149            |                          500     |              74624     |   int[]
| 1977           |                           37     |              74192     |   java.lang.Object[]
| 917            |                           72     |              66024     |   java.lang.reflect.Field
| **23819**      |                            -     |             **1593952**|   **(total)**

**gflog top 5 (java 11 / 1 million messages)**

| **Instances**  |  **Footprint/Instances (bytes)** |  **Footprint (bytes)** | **Type**
| ----------     |  -------------------------       | ------------------     | ----------------------------
| 3767           |                          189     |             712640     |   byte[]
| 3632           |                           24     |              87168     |   java.lang.String
| 1201           |                           72     |              86472     |   java.lang.reflect.Field
| 150            |                          497     |              74640     |   int[]
| 1977           |                           37     |              74192     |   java.lang.Object[]
| **24806**      |                            -     |             **1639096**|   **(total)**

**log4j top 7 (java 11 / 0 - "Hello world!")**

| **Instances**  |  **Footprint/Instances (bytes)** |  **Footprint (bytes)** | **Type**
| ----------     |  -------------------------       | ------------------     | ----------------------------
| 262144         |                            104   |              27262976  |   org.apache.logging.log4j.core.async.RingBufferLogEvent
| 262143         |                             32   |               8388576  |   org.apache.logging.log4j.util.SortedArrayStringMap
| 262144         |                             24   |               6291456  |   org.apache.logging.log4j.core.time.MutableInstant
| 438            |                           2574   |               1127784  |   int[]
| 585            |                           1860   |               1088376  |   java.lang.Object[]
| 5521           |                            148   |                817992  |   byte[]
| 5366           |                             24   |                128784  |   java.lang.String
| **815994**     |                              -   |            **45861064**|   **(total)**

**log4j top 7 (java 11 / 1 million messages)**

| **Instances**  |  **Footprint/Instances (bytes)** |  **Footprint (bytes)** | **Type**
| ----------     |  -------------------------       | ------------------     | ----------------------------
|  268410        |                            293   |              78834264  |   byte[]
|  262144        |                            104   |              27262976  |   org.apache.logging.log4j.core.async.RingBufferLogEvent
|  262729        |                             60   |              15768440  |   java.lang.Object[]
|  262144        |                             24   |               6291456  |   java.lang.StringBuilder
|  262144        |                             24   |               6291456  |   org.apache.logging.log4j.core.time.MutableInstant
|     455        |                           2481   |               1129080  |   int[]
|    6100        |                             24   |                146400  |   java.lang.String
| **1343666**    |                              -   |           **136581600**|   **(total)**

Note that JOL does not count off-heap memory and static roots. 
10 MB is added to gflog result. 8 MB is off-heap ring buffer. 2 MB is extra space in reserve.

<p align="center">
  <img src="https://github.com/epam/gflog/wiki/benchmarks-2021-04-08/memory-java11-noop.svg" width="90%" height="90%"/>
  <img src="https://github.com/epam/gflog/wiki/benchmarks-2021-04-08/memory-java8-noop.svg" width="90%" height="90%"/>
</p>