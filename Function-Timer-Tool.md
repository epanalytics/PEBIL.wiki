# Function Timer Tool #

The Function Timer Tool is used to add a function call to the beginning and end of each function in a binary. We currently have two uses for this:

1. Collecting the time spent in each function (inclusive -- function sub call time is included)
2. Collecting hardware counters for each function (inclusive)

We include checks that instrumentation libraries can use to account for recursion.

## How To Use It ##

### Prerequisites ###

Like for any PEBIL tool, the application must be compiled with `-g`. PEBIL must be [installed](https://github.com/epanalytics/PEBIL/wiki) and sourced:

```
source /path/to/pebil/bashrc
```

It is highly recommended that you create a whitelist before using this tool. Instrumenting every function can introduce a lot of overhead, which can skew results for time-dependent results, like function timing and hardware counter collection.

Additionally, PEBIL must be configured with PAPI in order to use a PAPI library.

### Instrumentation ###

To instrument with the Function Timer Tool, you must link the library. Otherwise, the instrumented binary will crash while trying to find instrumentation functions.

```
pebil --tool FunctionTimer --app <APP> --lnc <LIBRARY>
```

### The Function Timer ###

The Function Timing instrumentation library starts a timer at the beginning of each function, and stops the timer at the end of the function. This is a good tool for profiling the application and determining hot spots. Since it is inclusive, the time spent in functions called by the timed function will be included in the timed function's time. Thus, the reported time for `main` should be equivalent to the application time.

To instrument a binary with the Function Timer library:

```
pebil --tool FunctionTimer --app <APP> --lnc libtimer.so
```

This will generate the binary `<APP>.ftminst`.

#### Environment Variables ####

Here are some important variables that you may need to set in order to get the most accurate times:

* `FTIMER_CPU_FREQ=<FREQ>` Set the CPU frequency (in Hz). This is important because the underlying timer reads from the timestamp counter and requires the frequency in order to convert the counts into times. If you do not set this variable, the library will issue a warning and show the default frequency.
* `FTIMER_SHUTOFF=1` Setting this variable to anything except 0 will turn on the "Function Timer Shutoff" feature. This feature can be used to automatically shut off small functions which may be skew your reported times. When this feature is enabled, the library will calculate the average time spent in the function (up to that point in execution) and if that time does not meet a certain minimum, then the timers are shut off for good.
* `FTIMER_THRESHOLD=<#>` (Only when Shutoff is enabled) This is the minimum average time (in microseconds) that a function must meet in order to continue being timed. The default is 5000 microseconds.
* `FTIMER_ITERS=<#>` (Only when Shutoff is enabled) Doing the shutoff check is expensive and can also skew results, so we don't want to do it every time the function is executed. Instead, we perform the check every `FTIMER_ITERS` function executions. The default is every 100 function executions.

#### Output ####

As usual, one file of dynamic data is generated per rank. They have the format `<APP>.meta_<RANK>.ftiminst`.

At the top of each file, you will see two different application times. The first, the timestamp time, uses the same internal timer that the function timers use. The second uses the timeofday timer. They are both reported so that users can double-check that the internal timer is reporting sane times. If it is not, double-check that the CPU frequency environment variable is set properly. The two lines have the following format:

```
App <TIMER> time: <START> <END> <CalculatedAppTime>
```

Then, the time for each function is reported:

```
<FunctionName>:   Thread: <THREAD>   Time: <TIME>    Entries: <TimesFunctionExecuted>    Hash: <FunctionId>
```

All thread times are reported on the same line.

### The PAPI Collector ###

The Function PAPI Collection instrumentation library uses the PAPI API to collect hardware counters for each function. Collection is started (and restarted) at the beginning of each function, and stopped at the end of the function. This is a good tool for profiling the application and determining hot spots. It is very similar to the Function Timer library, in that any counts collected for function sub calls will be included in the calling function's counts.


PAPI must be installed and PEBIL must be [configured with PAPI](https://github.com/epanalytics/PEBIL/wiki) in order to use this library.


To instrument a binary with the PAPI collection library:

```
pebil --tool FunctionTimer --app <APP> --lnc libpapi.so,libpapifunc.so
```

This will generate the binary `<APP>.ftminst`.

#### Environment Variables ####

Here are some important variables that you may need:

* `FPAPI_HWC<N>=<PAPICOUNTER>` Set the Nth hardware counter, where N can be from 0 to 31. Please set the hardware counters in order (starting with 0, then 1, etc) with no gaps in the ordering. If no hardware counters are set, then the tool will capture PAPI_TOT_CYC by default. Lastly, the set hardware counters must be compatible.
* `FPAPI_HWC_SET_NUMBER=<#>` This will change the output file name to use the given number. This feature is useful for users who plan to collect many hardware counters and will require several runs to collect them all.
* `FPAPI_CPU_FREQ=<FREQ>` Set the CPU frequency (in Hz). The PAPI collection library includes the same timing functionality that the Function Timer library has. For these times to be accurate, you must set this variable. If you do not care about the times but you plan to use the Shutoff feature, you will need to set this variable.
* `FPAPI_SHUTOFF=1` Setting this variable to anything except 0 will turn on the "PAPI Collection Shutoff" feature. This is just like the Function Timer Shutoff feature described above.
* `FPAPI_THRESHOLD=<#>` (Only when Shutoff is enabled) This is the same as the `FTIMER_THRESHOLD` described above. The default is 5000 microseconds.
* `FPAPI_ITERS=<#>` (Only when Shutoff is enabled) This is the same as the `FTIMER_ITERS` described above. The default is every 100 function executions.

#### Output ####

As usual, one file of dynamic data is generated per rank. They have the format `<APP>.set_<SET>.meta_<RANK>.ftpapiinst`.

The output format is very similar to the Function Timer library output, with a couple exceptions. The first line of the file lists the hardware counters in order that they were set:

```
<HWC0> <HWC1> <HWC2> ...
```

Then, the time and hardware counts for each function is reported:

```
<FunctionName>:   Thread: <THREAD>   Time: <TIME>    Entries: <TimesFunctionExecuted>    Hash: <FunctionId>  <HWC0>  <HWC1>  <HWC2> ...
```

All thread times and counts are reported on the same line.