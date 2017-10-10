# Mnemosyne User Guide

Mnemosyne is a Linux command-line tool that generates the
Verilog code of the PLM controllers based on a set of YAML
configuration files. This page describes the tool interface and the
format of these configuration files. It also contains information on
how to configure and install the tool from the source code files.

1. <a href="#installation">Configuration and Installation</a>
1. <a href="#tool">Tool Interface</a>
1. <a href="#memory">Memory Library</a>
1. <a href="#compatibility">Compatibility Information</a>
1. <a href="#accelerator">Accelerator Memory Requirements</a>
1. <a href="#interface">Accelerator Interface</a>
1. <a href="#multiacc">Multi-Accelerator Optimization</a>
1. <a href="#config">Configuration Files</a>

This wiki also contains a list of simple [tutorial examples](Examples) to start using Mnemosyne.

<a name="installation" />

## Configuration and Installation

Mnemosyne has been implemented in C++. The current
  source files can be found on <a href="https://github.com/chrpilat/mnemosyne">GitHub</a>
  and they have been tested under Linux 16.04 LTS. Mnemosyne requires the following libraries for compilation and
execution:
- python-networkx
- libboost-all-dev
- libxml++2.6-dev
- glpk-utils

The tool can be configured and installed using CMake. One nice and
highly recommended feature of CMake is the ability to do out-of-source
builds. In this way you can make all your object files, various
temporary depend files, and even the binary executables without
cluttering up your source tree. To use out-of-source builds, create a
build directory in your top-level folder (technically, this can be
anywhere, but the top-level project folder seems to be a logical
choice). Next, change into your build directory and run <code>cmake</code>
pointing it to the directory of the top-level CMakeLists.txt.  For
example, the following set of commands configures Mnemosyne so
that the executable will be installed in <code>/opt/mnemosyne/bin</code>, while
the YAML files of the available memory libraries will be installed in
<code>/opt/mnemosyne/share</code>:

```
  mkdir build
  cd build
  cmake .. -DCMAKE_INSTALL_PREFIX=/opt/mnemosyne
```

 The tool can be then compiled and installed with the
following commands:

```
  make
  make install
```

After installation, the current version of the memory
libraries will be available in the directories <code>
&lt;target_path&gt;/share/tech/&lt;tech&gt;</code> (for each target technology <code>tech</code>). These directories will contain the Verilog files of the wrappers
around the memory IPs and the YAML file
containing the list of available memory IPs, along with technology-related
information (e.g. area).

<a name="tool" />

## Tool Interface

The command-line interface of Mnemosyne is the following:

```text
              .:: Mnemosyne ::.
 Columbia University, Copyright (c) 2014-2017

Revision: 55fc8cf7a9d90f6610fffa7d61e1c2dff4b4c596(master)

 == Command-line parameters:

General options:
  --help                                Print help message
  -v [ --verbosity ] arg (=0)           Verbosity level
  --config arg                          Configuration file

Input options:
  --name arg                            Name of the component
  --memlib arg                          Library of memory IPs (YAML)
  --mode arg (=opt)                     Execution mode (batch, opt)
  --opt-goal arg (=AREA_HEURISTIC)      Optimization goal:
                                          AREA_HEURISTIC: Area Minimization
  --disable-optimization arg            Disable specific optimizations
                                        (COLORING,ADDRESS_SPACE,INTERFACE)

Batch-mode options:
  --interfaces arg                      List of memory interfaces
  --width arg                           Array bitwidth
  --height arg                          Array height (in words)

Optimization-mode options:
  --input-cgraph arg                    Compatibility graph (YAML)
  --acc-config arg                      Accelerator configuration (YAML)
  --acc-interface arg                   Accelerator interface (YAML)
  --acc-list arg                        List of accelerators' configurations
                                        (YAML)

Output options:
  --target-verilog-dir arg (=./output)  Output directory (Verilog files)
  --verilog-name arg                    Verilog filename (memory subsystem)
  --temp-dir arg (=./work)              Temporary directory
  --export arg                          Export mode:
                                          IPXACT: Vivado IP-XACT component
                                          CTOSIP: Cadence C-to-Silicon vendor
                                                  RAM
                                          STRATUSIP: Cadence Stratus memory IP
  --generate-top-plm arg (=0)           Generate top module of memory subsystem
  --top-name arg                        Name of top module
  --top-verilog-name arg                Verilog filename (top module)
  --target-export-dir arg (=./output)   Output directory (Export files)

```

Specifically, the general options are:
- <code>help</code> prints the above message window.
- <code>verbosity</code> indicates the verbosity level for the tool. The
  default level only reports minimal information, like the number of
  generated PLM controllers and the total area of the resulting memory
  subsystem.  Increasing the verbosity level allows the user to get
  additional information about the tool execution.
- <code>config</code> specifies the <a href="#config">YAML configuration file</a>, whose options can
  be then overwritten with explicit command-line options.

The input options for all execution modes are:
- <code>name</code> specifies the name of the accelerator. It is used to
  eventually determine the name of the top component and the file containing the generated
  memory subsystem.
- <code>memlib</code> specifies the <a href="#memory">YAML file</a> of the memory library (i.e. list of
  available memory IP blocks) to be used for creating the accelerator memory
  subsystem.
- <code>mode</code> specifies the execution mode:
    - <code>batch</code>: only one single memory IP is generated;
    - <code>opt</code>: multiple data structures are analyzed for identifying sharing opportunities.
- <code>opt-goal</code> specifies which is the algorithm used to perform optimization:
    - <code>AREA_HEURISTIC</code>: area minimization (default)
- <code>disable-optimization</code> specifies that the given optimization must be disabled. This option can be repeated several times with different values:
    - <code>COLORING</code>: disabling the interface coloring optimization;
    - <code>ADDRESS_SPACE</code>: disabling the sharing of data structures with compatibile address spaces;
    - <code>INTERFACE</code>: disabling the sharing of data structures with compatibile interfaces.

The options for the batch-mode execution are:
- <code>interfaces</code> specifies the list of interfaces for the memory block to be generate.
- <code>width</code> specifies the width (in bits) of the data to be stored.
- <code>height</code> specifies the number of data words to be stored.

The options for the optimization-mode execution are:
- <code>input-cgraph</code> specifies the <a href="#compatibility">YAML file</a> describing the compatibilities among the data structures to be stored into the PLM.
- <code>acc-config</code> specifies the <a href="#accelerator">YAML file</a> containing the data
  structures to be stored into the PLM.
- <code>acc-interface</code> specifies the <a href="#interface">YAML file</a> containing the
  interface of the component to be
  attached to the generated memory subsystem.
- <code>acc-list</code> specifies the <a href="#multiacc">YAML file</a>  containing the
  configurations of the accelerators to be optimized concurrently.

The output options for all execution modes are:
- <code>target-verilog-dir</code> specifies which is the directory where the
  output files will be generated.
- <code>verilog-name</code> specifies the name of the output Verilog file that will be generated.
- <code>temp-dir</code> specifies the name of the temporary directory.
- <code>export</code> specifies the export modes to be activated. This option can be repeated several times with different values:
    - <code>IPXACT</code>: description of the memory IP in IP-XACT format suitable for Xilinx Vivado Design Suite;
    - <code>CTOSIP</code>: description of the memory IP in the vendor RAM format suitable for Cadence C-to-Silicon;
    - <code>STRATUSIP</code>: description of the memory IP in the vendor RAM format suitable for Cadence Stratus HLS.
- <code>generate-top-plm</code> specifies whether the top PLM module (i.e., the one containing all the PLM modules) has to be generated.
- <code>top-name</code> specifies the name of the top module containing the PLM modules and the component to be connected.
- <code>top-verilog-name</code> specifies the name of the Verilog file containing the top module to be generated.
- <code>target-export-dir</code> specifies which is the directory where the
 files generated by the export mode will be generated.

<a name="memory" />

## Memory Library

The memory library contains the list of memory IPs that are available to create
the multi-bank architecture of the accelerator memory subsystem and store all
the data structures.  Besides default memory libraries, it is possible to
defined user-specific libraries with a custom set of memory IPs, including more
complex macro-blocks.

This section describes how to specify a memory library to be used by Mnemosyne when creating the accelerator memory subsystem. A custom library can
be specified in YAML as follows:

```yaml
name: mymemorylibrary
memory_ip:
 - type           : [...]
   [...]
 - type           : [...]
   [...]
 - type           : [...]
   [...]
 - type           : [...]
   [...]
```

This memory library contains four memory IPs, each of them represented by the tag <code>type</code> with 
the name of the memory IP.
Indeed, each tag <code>memory_ip</code> represents a memory IP block that can be used by
the tool. This tag must have the following elements:
- <code>width</code> represents the bitwidth of the data to be stored;
- <code>height</code> represents the number of elements that can be stored in the memory IP;
- <code>file</code> indicates the Verilog file that contains the defintion of the component that wraps the
actual memory IP provided by the technology vendor;
- <code>area</code> indicates the resource requirements for this memory IP (e.g. um<sup>2</sup> in case
of CMOS technology or number of BRAMs in case of FPGA technology);
- <code>interfaces</code> specifies the list of interfaces offered by the memory IP. Each of them can be specified as ''r'' (read-only), ''w'' (write-only), or ''rw'' (read/write).

For example, a dual-port memory IP for CMOS technology capable to store 1,024 32-bit elements can be specified 
as follows:
```yaml
 - type           : SRAM_1024x32
   height         : 1024
   width          : 32
   interfaces     : [rw, rw]
   area           : [...]
   file           : [...]
```

A PLM controller that is implemented with this memory IP will contain a certain
number of modules named <code>SRAM_1024x32</code>, whose definition is specified
inside the given file.

<a name="compatibility" />

## Compatibility Information

The memory compatibility graph specifies the relationships among the data
structures. The graph is represented by a text file that is organized as
follows:
```yaml
nodes: [...]
edges:
  - compatibility : [...]
    type          : [...]
  - compatibility : [...]
    type          : [...]
  - compatibility : [...]
    type          : [...]
```

where the tag <code>nodes</code> represents the list of nodes to be
stored in the PLM, while the tag <code>edges</code> denotes the list of compatibility edges (i.e., each pair of two compatible nodes).

> ### Notice
> The list of nodes in the memory compatibility graph must match the
> list of data structures in the configuration
> file. Specifically, the memory compatibility graph must contain one
> node for each of the data structures.

 The list of nodes is specified as follows:

```yaml
nodes : [A0, A1, A2]
```

where the names of the data structures are reported in the list. Note that there has to be at least a tag with name <code>A0</code> in the configuration file of the
accelerator.
An edge is specified instead as follows:
```yaml
edges:
    [...]
    - compatibility : [A0, A1]
      type          : b
    [...]
```

where the tag <code>compatibility</code>  contains the pair of nodes, while the text contained in 
the tag <code>type</code>  specifies the type of
compatibility. Currently, the following types are supported: *address-space
compatibility* (type **a**) and *memory-interface compatibility* (type
**b**).

> ### Notice
> Mnemosyne adopts a conservative approach. Hence, if there is no
> edge between two nodes, the tool assumes that the two corresponding
> data structures are not compatible and behaves accordingly (e.g. it
> does not share memory IPs between the two nodes).

<a name="accelerator" />

## Accelerator Memory Requirements

This section describes the format of the YAML file that is used to specify which
data structures have to be stored in the PLM, along with the associated
information necessary to create the proper micro-architecture of the memory
subsystem. The file is organized as follows:
```yaml
arrays:
  - name       : [...]
    [...]
  - name       : [...]
    [...]
  - name       : [...]
    [...]
```
where each tag <code>name</code>  represents a data structure to be stored in the PLM.
Each of these tags must have the following attributes:
- <code>name</code> represents the name of the data structure;
- <code>width</code> represents the bitwidth of the data structure;
- <code>height</code> represents the number of elements to be stored;
- <code>interfaces</code> specifies the list of all interfaces required by the processes of the accelerator logic to access the data structure. 

\begin{lattention}
Mnemosyne assumes a specific order of the interfaces: write interfaces must be specified
first, followed by read/write interfaces, and then read interfaces.
\end{lattention}

### Buffer definition

Each buffer must also contain information about the processes that
access the data structure, along with details about the corresponding interfaces
and the access pattern. The list of processes is specified as follows:

```yaml
  - name       : [...]
    [...]
    processes  :
      - name       : [...]
        [...]
```

where each tag <code>process</code>  has the following attributes:
- <code>name</code>  represents the name of the process 
- <code>interfaces</code>  specifies which interfaces (positional index with respect to the general list) are used by the current process;
- <code>read_pattern</code>  specifies the access pattern for the read interfaces of the current process (optional);
- <code>write_pattern</code> specifies the access pattern for the write interfaces of the current process (optional).

For example, let us assume to have a 2,048 16-bit array named <code>A0</code>, which is written by process <code>producer</code> with one interface and
read by process <code>consumer</code> with two interfaces. The buffer is then
specified as follows:
```yaml
  - name       : A0
    height     : 2048
    width      : 16
    interfaces : [w, r, r]
    processes  :
      - name       : producer
        interfaces : 0
      - name       : consumer
        interfaces : [1, 2]
```

### Interface sharing 

Additional tags can be used to specify compatibility between the interfaces. For
example, let <code>B0</code> be a data structure written by process <code>producer</code>  and
read by two processes <code>consumer_one</code> and <code>consumer_two</code> executing
serially. The buffer is then defined as follows:
```yaml
  - name       : B0
    height     : 2048
    width      : 16
    interfaces : [w, r, r]
    processes  :
      - name       : producer
        interfaces : 0
      - name       : consumer_one
        interfaces : 1
      - name       : consumer_two
        interfaces : 2
```

Then, since the two read processes never access the data structure at the same time,
it is possible to specify that interfaces <code>1</code> and <code>2</code> can be shared. This can 
be specified by adding the tag <code>sharing</code> as follows:
```yaml
  - name       : B0
    height     : 2048
    width      : 16
    interfaces : [w, r, r]
    processes  :
      - name       : producer
        interfaces : 0
      - name       : consumer_one
        interfaces : 1
      - name       : consumer_two
        interfaces : 2
    sharing    : [1, 2]
```
Mnemosyne then generates a PLM micro-architecture that minimizes the
memory IPs with the proper logic to drive the requests from the processes.

<a name="interface" />

## Accelerator Interface

The YAML file describing the accelerator interface is used to generate the
connection between process interfaces and the corresponding interfaces of
the generated PLM controllers. This is simply a translation of the
Verilog/VHDL interface of the module.
The file is organized as follows:
```yaml
name: [...]
interface:
   - id: [...]
     [...]
   - id: [...]
     [...]
```
where each tag<code>id</code> specifies the name of a port of the module (as indicated in the
corresponding Verilog/VHDL file). Each tag must have the following attributes:
- <code>dir</code> specifies the direction of the port (either <code>input</code> or <code>output</code>);
- <code>size</code> specifies the size of the port (in bits).

Examples of port descriptions are shown below:
```yaml
name: [...]
interface:
   - id  : clk
     dir : input
     size: 1 
   [...]
   - id  : A0_D0
     dir : output
     size: 32 
   [...]
   - id  : A1_Q0
     dir : input
     size: 32
```
where the clock port is defined as a single-bit input port, while the data ports of two memory interfaces for accessing a 32-bit data structures have the corresponding direction and size.

<a name="multiacc" />

## Multi-Accelerator Optimization

Mnemosyne can be also used to optimize the memory subsystem of multiple
accelerators executing in time multiplexing. For this, it is necessary to
specify a YAML configuration file, which contains information (i.e. accelerator
configuration, interface, and compatibility graph) about each accelerator.
The file has the following format:

```yaml
accelerator:
  - name          : [...]
    [...]
  - name          : [...
    [...]
```

where each tag <code>name</code> contains the name and the description of an
accelerator that shares the memory IPs with all the others. Note that the
positional index of the accelerators in this list corresponds to the id used for
the configuration of the macro-block by the device driver.
Each of these tags must have the following attributes:
- <code>cgraph</code> is the path to the <a href=#compatibility>compatibility graph</a> of the accelerator;
- <code>acc_config</code> represents the path to the <a href=#accelerator>accelerator configuration</a>;
- <code>acc_interface</code> contains the path to the <a href=#interface>accelerator interface</a>.

In this execution mode, Mnemosyne does not require any changes to the configuration files of each single accelerator. So the suggested approach is:
1. generate the configuration files for each single accelerator;
1. validate the generated memory subsystem with RTL simulation;
1. create the configuration file for multi-accelerator optimization by wrapping 
these generated configuration files for each single accelerator.

Let <code>Sort</code> and <code>Debayer</code> be two accelerators to be executed in
time multiplexing as in the example contained in the folder<code>example/multiacc</code>. We can create a single macro-accelerator called <code>multiacc</code>
with a unique memory subsystem by executing Mnemosyne as follows:
```bash
  mnemosyne --memlib /opt/mnemosyne/share/tech/virtex7/virtex7_memlib.yaml --acc-list ./multiacc_config.yaml --name multiacc
```

where the file <code>multiacc_config.yaml</code> is organized as follows:

```
accelerator:
  - name          : sort_0
    cgraph        : ./sort_cgraph.yaml
    acc_config    : ./sort_0_config.yaml
    acc_interface : ./sort_0_interface.yaml
  - name          : debayer_0
    cgraph        : ./debayer_cgraph.yaml
    acc_config    : ./debayer_0_config.yaml
    acc_interface : ./debayer_0_interface.yaml
```

<a name="config" />

## Configuration Files

Mnemosyne also support configuration files with a subset of the parameters. This is particularly useful when Mnemosyne has to be executed multiple times with different values only for part of the parameters. For example, Mnemosyne can be used to design several 1,024x32 memories with the following configuration file:

```yaml
mode               = batch
memlib             = /opt/mnemosyne/share/tech/virtex7/virtex7_memlib.yaml
height             = 1024
width              = 32
```

where each command-line parameter is stored in the form <code>&lt;parameter_name&gt; = &lt;parameter_value&gt;</code>. Then, Mnemosyne can be invoked as follows:

```bash
  mnemosyne --config config.cfg --interfaces w,r --name mem_1024x32_1w1r
  mnemosyne --config config.cfg --interfaces w,r,r --name mem_1024x32_1w2r
  mnemosyne --config config.cfg --interfaces w,r,r,r,r --name mem_1024x32_1w4r
```

The parameters in the configuration file can be overwritten by redefining the value in the command line. For example, an alternative 512x32 memory can be designed as follows:
```bash
  mnemosyne --config config.cfg --interfaces w,r --height 512 --name mem_512x32_1w1r
```


