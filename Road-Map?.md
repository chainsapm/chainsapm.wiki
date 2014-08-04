# Road Map
There really isn't one. I'm writing this utility in my spare time mainly for learning but also to bring some deeper topics into the opensource space. Tentatively I plan to do the following; mind you this is a wish list more so than a guarantee.

## Specific Goals
These goals are some of my "get it working" to see "if it can be done" ideas. These ideas will more than likely muddy up the first series of commits but will probably be branched if I feel it's getting weird. However frivolous they might seem, they also drive some long term decisions. These are in no particular order and may come AFTER all of the other profiling details are hammered out.

- Correlate SqlClient executions to the corresponding execution plan
- Support custom IL injection
- Rewrite IL for some troublesome Microsoft assemblies I work with on a regular basis
- Create a server/host architecture for remote monitoring
- Create a Kibana interface for the remote monitoring application
- Create an Elasticsearch interface for holistic monitoring
- Create a Splunk interface for holistic monitoring


## Profiling General
1. Function tracking / stack traces
  1. Provide a configurable way to capture ELT for specified methods
  1. Support inheritance
  1. Generate shadow stacks
  1. Generate snapshots
  1. Generate path of data execution from well defined entry points
    1. ASP.NET Web Forms
    1. MVC
    1. WCF
    1. Web Services
    1. Windows Forms Applications
    1. Windows Services Applications
    1. Console Applications
    1. WPF Applications

1. Track exceptions
  1. Both handled and unhandled
  1. Configurable filtering
  1. Support inheritance

1. Track system suspension events

1. Track garbage collection
  1. Provide light weight tracking
  1. Provide deep inspection of GC events

1. Track memory allocations
  1. Provide light weight and selective tracking
  1. Provide heavy weight tracking

1. Track remoting calls
  1. Including calls across application boundaries

1. Track threads
  1. Synchronous
  1. Asynchronous

1. Track applications pools
  1. Creation / Deletion

1. Track assembly loading and unloading
  1. Track dynamic assemblies