# PEBIL #

PEBIL is a binary instrumenter. It is capable of parsing, analyzing, and modifying a binary application. PEBIL produces information both statically (offline analysis of the binary) and dynamically (runtime analysis). When PEBIL is used to instrument an application, it also produces a .static file which contains all the static information PEBIL was able to extract from the binary. After running an instrumented application, additional output is automatically produced.

## SST Users ##

Check out [this README](https://github.com/epanalytics/PEBIL/wiki/README-for-SST-Users) for instructions on building and running PEBIL 
for use with SST.

## Quick Links ##

Already know how to use PEBIL and just looking for more information on something? You can find that here:

* [Basic Block Counting Tool](https://github.com/epanalytics/PEBIL/wiki/Basic-Block-Counting-Tool)
* [Cache Simulation Tool](https://github.com/epanalytics/PEBIL/wiki/Address-Stream-Intercept-Tool)
* [Function Counter Tool](https://github.com/epanalytics/PEBIL/wiki/Function-Counting-Tool)
* [Function PAPI Tool](https://github.com/epanalytics/PEBIL/wiki/Function-Timer-Tool)
* [Function Timer Tool](https://github.com/epanalytics/PEBIL/wiki/Function-Timer-Tool)

Want more information about another tool? Send us an e-mail!

## About ##

There are three parts to the PEBIL tool:

1. The source code (located in `src`)
2. The tools that instrument a binary with code (located in `tools`)
3. The runtime libraries that can be called by instrumented binaries (located in `instcode`)

## How To PEBIL ##

### Cloning, Configuring, and Compiling ###

NOTE: The most up-to-date features are on the `development` branch. The `master` branch is currently deprecated and should probably not be used. 

For most users, the following should be enough to start:

```
git clone https://github.com/epanalytics/PEBIL.git
cd pebil
git checkout development
./configure --disable-static
make clean
make all install -j
```

#### Configuring the Compiler ####

If you have several compilers on your system, however, it may be necessary to select which one you are using. PEBIL will try to use GNU compilers. If your application uses an Intel MPI, we highly recommend compiling PEBIL with the Intel MPI compiler as well:

```
./configure --disable-static MPICC=mpiicc
```

To be safe, it is best to just configure it with exactly the compilers you want to use. For example, for a fully intel application, configure PEBIL with:

```
./configure --disable-static CC=icc CXX=icpc FC=ifort MPICC=mpiicc MPICXX=mpiicpc MPIFC=mpiifort
```

#### Configuring with PAPI ####

If you would like to use any of PEBIL's PAPI tools, you will need to configure PEBIL to enable it:

```
./configure --disable-static --enable-papi
```

This configuration will search your system for papi in the "normal" places. If it cannot find it, or you want to select a particular PAPI location, you can do that with:

```
./configure --disable-static --enable-papi PAPI_PATH=/path/to/papi
```

#### Configuring MPI C++ Bindings ####

Some versions of MPI/C++ allow for binding MPI (e.g. MPI::Init instead of MPI_Init). Some do not. PEBIL needs to make sure to blacklist functions like this, so we assume that the compiler allows for this. If, after building, you run into an error like:

```
__pebil__tmp.cxx: In function ‘int main(int, char**)’:
__pebil__tmp.cxx:7:1: error: ‘MPI’ has not been declared
 MPI::Init(argc, argv); MPI::Finalize();
```

Then your compiler does not allow this and you need to disable this at configuration time with:

```
./configure --disable-static --disable-mpicxxbind
```

### Using PEBIL ###

The format for using most pebil tools will look something like:

1. Source the pebil tool: `source /path/to/pebil/bashrc`
2. Instrument the compiled application (it must be compiled with `-g`) with the chosen tool: `pebil --tool <ChosenTool> --app <AppName>`
3. Instrumenting the application will generate a new binary, usually of the form `<AppName>.<Tool>inst`
4. Run the generated binary as you would run your application (same arguments, same environment): `mpirun -np N <AppName>.<Tool>inst <arg1> <arg2> ...`

#### Measuring Per Instruction ####

Many tools will measure and report statistics at the basic block level. If this is not fine-grained enough, some tools will offer the ability to report statistics at the instruction level instead. To do this:

```
pebil --tool <ChosenTool> --app <AppName> --perinsn
```

#### Instrumenting MPI Applications ####

PEBIL is able to recognize an MPI application and will instrument it accordingly. No further options needed!

#### Instrumenting OpenMP Applications ####

For applications that use more than one thread, please instrument with the `--threaded` option. This will instrument the application in a way that handles the thread register. Note that this option may not be available for all tools.

```
pebil --tool <ChosenTool> --app <AppName> --threaded
```

#### Blacklisting/Whitelisting Functions ####

You many run into a situation where there are some functions you do not want to instrument. This could happen for performance or correctness reasons. To stop PEBIL from instrumenting those functions, create a file with each function name on its own line:

```
function1
function2
function3
...
```

The file can be called whatever you like. Please note that the function name must be exactly as it appears in the symbol table, like mangled functions in a C++ application. To instrument with the blacklist:

```
pebil --tool <ChosenTool> --app <AppName> --fbl <BlacklistFileName>
```

If there are specific functions that you want to instrument, you can instead create a whitelist. This works just like the blacklist, but to tell pebil that it is a whitelist, add a `*` at the top of the file like so:

```
*
function1
function2
function3
...
```

Please note that for MPI applications, the function that calls MPI_Init (or whatever version of that function) MUST be included in the whitelist.


#### Saving All Registers ####

Sometimes PEBIL cannot perfectly analyze the binary and may think that a register is free to use when it isn't. When this happens, the instrumented application usually fails horrendously. To get around this, you can force PEBIL to save all registers before using them:

```
pebil --tool <ChosenTool> --app <AppName> --saveall
```

#### Changing the Binary Extension ####

When instrumenting a binary with a tool, the generated binary usually has the form `<AppName>.<extension>`. Tools have their own default extensions (e.g. `<AppName>.jbbinst` for the basic block counter). If you want to change the extension to something other than the default without having to do a separate `mv` instruction, you can do:

```
pebil --tool <ChosenTool> --app <AppName> --ext <Extension>
```

#### Printing Extra Debugging Information (Developer's Only) ####

Sometimes the instrumented binary seg faults. It happens. We can provide two extra files to help debug what happened:

* The function map lists each function (relocated or not), the hash,
  the first instruction address (inclusive) and the last instruction
  address (exclusive).
* The instruction map lists each non-instrumentation relocated instruction
  and its corresponding original instruction.

```
pebil --tool <ChosenTool> --app <AppName> --printinsnmaps
```