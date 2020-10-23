# Function Counting Tool #

This is an even simpler version of the [Basic Block Counter Tool](https://github.com/epanalytics/PEBIL/wiki/Basic-Block-Counting-Tool). Instead of instrumenting every block, it instruments the head block of each function, offering a light-weight solution to generating a more complete whitelist.


## How To Use It ##

### Prerequisites ###

Like for any PEBIL tool, the application must be compiled with `-g`. PEBIL must be [installed](https://github.com/epanalytics/PEBIL/wiki) and sourced:

```
source /path/to/pebil/bashrc
```

### Instrumentation ###

To instrument with the function counter tool: `pebil --tool FunctionCounter --app <APP>`.

These will do a basic instrumentation. Threaded instrumentation is available for this tool.

### Generated Files ###

The instrumentation will several files:

1. `<APP>.fncinst`, which is your instrumented binary
2. `<APP>.fncinst.static`, which is a file that details the static analysis for each head block instrumented. 
3. `<APP>.fncinst.callTree`, which is a call tree generated from static information provided by the binary
4. `<APP>.fncinst.hiddenFunctions`, which lists all the functions that were not instrumented and why

### Dynamic Data ###

Run the instrumented binary like you would run your binary:

```
./<APP> <APP arguments>
```

This will generate one file for each rank, with the name `<APP>.r<RankId>.t<#Ranks>.fncinst`. Each file has a format just like the Basic Block Counter Tool.