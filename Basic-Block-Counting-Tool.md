# Basic Block Counting Tool #

PEBIL's most-used tool is the Basic Block Counting Tool. This very simple tool instruments each block in the application with a counter, and counts how many times the block is executed. This low-impact tool is a very good tool to use first because these dynamic counts plus the static information it generates can quickly tell you a lot about your application:

* which blocks/loops/functions executed the most instructions
* which blocks/loops/functions moved the most memory
* which blocks/loops/functions were called the most

A post-processing tool, like PerfPal, will be likely be required to consume the data and present it in a meaningful way. 

## How To Use It ##

### Prerequisites ###

Like for any PEBIL tool, the application must be compiled with `-g`. PEBIL must be [installed](https://github.com/epanalytics/PEBIL/wiki) and sourced:

```
source /path/to/pebil/bashrc
```

### Instrumentation ###

To instrument with the basic block counter, one of the following tool options can be used:

1. `pebil --tool BasicBlockCounter --app <APP>`
2. `pebil --typ jbb --app <APP>`

These will do a basic instrumentation. Per instruction instrumentation and threaded instrumentation have been implemented for this tool.

### Generated Files ###

The instrumentation will several files:

1. `<APP>.jbbinst`, which is your instrumented binary
2. `<APP>.jbbinst.static`, which is a file that details the static analysis for each block instrumented. 
3. `<APP>.jbbinst.callTree`, which is a call tree generated from static information provided by the binary
4. `<APP>.jbbinst.hiddenFunctions`, which lists all the functions that were not instrumented and why

### Dynamic Data ###

Run the instrumented binary like you would run your binary:

```
./<APP> <APP arguments>
```

This will generate one file for each rank, with the name `<APP>.r<RankId>.t<#Ranks>.jbbinst`. Each file has the following format:

```
# BLK Sequence  Hashcode  ImageSequence AllCounter  # File:Line Function  Address
# ThreadId  ThreadCounter

# LPP Hashcode  ImageSequence AllCounter  # File:Line Function  Address
# ThreadId  ThreadCounter

BLK 0 0x10000100010000  0 1 # __pebil_no_string__:0 _start  0x400e00
  0 1
BLK 2 0x10000600010000  0 1 # main.c:71 main  0x400f10
  0 1
BLK 3 0x10000600020000  0 1 # main.c:71 main  0x400f2b
  0 1
...

LPP 0x10000a00020000  0 1 # stream.c:48 work_stream 0x401240
  0 1
LPP 0x10000a00060000  0 1 # stream.c:48 work_stream 0x40127d
  0 1
...
```

* The block sequence number is the order which the counts are stored. This is not usually useful unless you are trying to debug something.
* The block/loop hashcode is unique hash for the block/loop. For more information about the block/loop, see the static file.
* The image number refers to which "image" or application is instrumented. PEBIL is currently only able to instrument a single image so this should always be 0.
* The AllCounter is the number of times the block/loop was executed across all threads.
* The File, Line, Function, and Address should match the information about the block/loop in the static file.
* The ThreadId is the thread number (starting with 0).
* The ThreadCounter is the number of times the block/loop was executed by thread ThreadId