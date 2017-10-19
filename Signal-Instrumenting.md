# Signal Instrumenting
>This is an experimental feature, on the instrumenting-sizes branch.

You have created a chisel circuit and you tried to figure out the right sizes for everything.
Did you get it right.
This feature provides a tool for figuring that out.
When enabled, for every signal that is computed, the interpreter keeps the following information.
* The minimum value seen for the signal.
* The maximum value seen for the signal.
* A histogram with configurable number of bins, that records how the many times values appear with each bin.
These values are printed out in a convenient CSV format.

### How to use
When launching your test harness, using the Chisel-testers Driver (or subclasses of it), you can specify the following options.
```
  -fimbu, --fint-monitor-bit-usage
                           turn on bit monitoring, turns on stats for wires
  -fimof, --fint-monitor-output-file <name-of-output-file>
                           write monitoring stats to this file name instead of standard out
  -fimhb, --fint-monitor-histogram-bins <number-of-bins>
                           keeps this number of bins for histogram of bit usages, must be power of 2, default is none
  -fitt, --fint-monitor-track-temps
                           keep bit usage stats for temp nodes, default is false
  -fippms, --fint-pretty-print-monitor-stats
                           columnizes bit usage monitor reports
```

For example if you are running at test like this
```scala
  iotesters.Driver.execute(Array.empty, () => new MyCircuit) { dut =>
    new MyCircuitTester(dut)
  }
```
Change it like this to put the instrumentation in the file **signal-data.csv** keeping 16 bins of histogram data for all non-temporary signals.
```scala
  val myArgs = Array("-fimbu", "-fimof", "signal-data.csv", "-fimhb", "16")
  iotesters.Driver.execute(myArgs, () => new MyCircuit) { dut =>
    new MyCircuitTester(dut)
  }
```
T
