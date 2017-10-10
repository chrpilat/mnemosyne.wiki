# Mnemosyne Examples

After installing Mnemosyne (<a href="Tutorial#installation">details</a>), the folder <code>&lt;destination_dir&gt;/examples</code> contains ready-to-use examples to understand the functionality of Mnemosyne.

1. <a href="#batch">Batch Execution</a>
1. <a href="#compatibility">Compatibility Information</a>
1. <a href="#multiacc">Single- and Multi-Accelerator Optimization</a>

All these examples assume that the tool is installed into the directory <code>/opt/mnemosyne</code> and the <code>mnemosyne</code> is in the system path. In case of a different installation path, the examples below must be accordingly updated. Conversely, the folder <code>examples</code> in the target installation path is properly configured and ready-to-use. So, we suggest to run/modify the examples from that directory.

<a name="#batch">

## Batch Execution

> **Folder**: <code>examples/batch</code>

The given example in the directory <code>examples/batch</code> can be executed as follows:
```bash
make -f Makefile.mnemosyne virtex7
make -f Makefile.mnemosyne saed32nm
```

This example shows how to execute Mnemosyne in batch mode to generate a 1,024x32 memory IP having one write and one read memory interfaces for the Xilinx Virtex7 FPGA technology and the Synopsys SAED 32nm CMOS technology, respectively. To this end, the tool can be also directly invoked as follows:

```bash
mnemosyne --memlib /opt/mnemosyne/share/tech/virtex7/virtex7_memlib.yaml --mode batch --height 1024 --width=32 --name plm_1024x32_1w1r --interfaces=w,r
```

The generated memory module is named <code>plm_1024x32_1w1r</code> (i.e., this is the name of the component to be instantiated for integration), while the corresponding Verilog file is generated into the directory <code>output</code>. These options can be also listed in a configuration file (e.g., <code>config.cfg</code>):
```yaml
mode               = batch
name               = plm_1024x32_1w1r
memlib             = /opt/mnemosyne/share/tech/virtex7/virtex7_memlib.yaml
width              = 32
height             = 1024
interfaces         = w,r
```
and the tool can be invoked as follows:
```bash
mnemosyne --config config.cfg
```

This mode is particularly useful for scripting.

<a name="#compatibility">

## Compatibility Information

> **Folder**: <code>examples/compatibility</code>

The given example in the directory <code>examples/compatibility</code> can be executed as follows:
```bash
make -f Makefile.mnemosyne test_0
make -f Makefile.mnemosyne test_1
```
This example shows how to execute Mnemosyne for the optimization of accelerator data structures with different compatibility information. Specificallly, the PLM must implement four data structures, as shown in the file <code>array_info.yaml</code>.
```yaml
arrays:
  - name       : A0
    height     : 12288
    width      : 16
    interfaces : [w, r]
  - name       : B0
    height     : 12264
    width      : 16
    interfaces : [w, r]
  - name       : C0
    height     : 12264
    width      : 16
    interfaces : [w, r]
  - name       : D0
    height     : 12264
    width      : 16
    interfaces : [w, r]
```
while two alternative *memory compatibility graphs* are provided in the files <code>cgraph_0.yaml</code> and <code>cgraph_1.yaml</code>, respectively. These two files have different compatibility types between <code>A0</code> and <code>B0</code>, and between <code>B0</code> and <code>C0</code>. These differences are reflected in the results, where <code>cgraph_0.yaml</code> obtains the following PLM configuration:
```
Number of generated wrappers = 2
Wrapper = plm_unit__accelerator_A0 {A0}
---Number of banks = 12x(1024x16)
---Area of the banks = 12.00000
Wrapper = plm_unit__accelerator_B0__accelerator_C0__accelerator_D0 {B0,D0,C0}
---Number of banks = 12x(1024x16)
---Area of the banks = 12.00000
Total memory area = 24.00000
Local data        = 95.85938 KB
Size of PLM       = 48.00000 KB (-49.92665%)
```
and <code>cgraph_1.yaml</code> obtains the following PLM configuration:
```
Number of generated wrappers = 3
Wrapper = plm_unit__accelerator_A0 {A0}
---Number of banks = 12x(1024x16)
---Area of the banks = 12.00000
Wrapper = plm_unit__accelerator_C0 {C0}
---Number of banks = 12x(1024x16)
---Area of the banks = 12.00000
Wrapper = plm_unit__accelerator_B0__accelerator_D0 {B0,D0}
---Number of banks = 12x(1024x16)
---Area of the banks = 12.00000
Total memory area = 36.00000
Local data        = 95.85938 KB
Size of PLM       = 72.00000 KB (-24.88998%)
```

While the amount of local data is the same (95.86 KB) since it only depends on the data structures to be stored, different compatibility information leads to different memory configurations, with two memory wrappers in the first case (24 BRAMs) and three wrappers in the second case (36 BRAMs).  

<a name="#multiacc">

## Single- and Multi-Accelerator Optimization

> **Folder**: <code>examples/multiacc</code>

The given example in the directory <code>examples/multiacc</code> can be executed as follows:
```bash
make -f Makefile.mnemosyne sort
make -f Makefile.mnemosyne debayer
make -f Makefile.mnemosyne multiacc
```

This example shows how to generate the PLM of two distinct accelerators (i.e., *sort* and *debayer*), and then how to combine them into a single accelerator that shares the memory subsystem. For instance, the tool can be executed as follows for the *sort* accelerator:
```bash 
mnemosyne --config config_sort.cfg --memlib /opt/mnemosyne/share/tech/saed32nm/saed32nm_memlib.yaml
```
where the file <code>config_sort.cfg</code> contains the following information:
```yaml
mode               = opt
name               = sort_0
opt-goal           = AREA_HEURISTIC
input-cgraph       = sort_cgraph.yaml
acc-config         = sort_0_config.yaml
acc-interface      = sort_0_interface.yaml
target-verilog-dir = ./output_sort
top-name           = top_sort_0_rtl
```
Specifically, for each accelerator, we provide a file describing the interface of the accelerator logic (<code>sort_0_interface.yaml</code> and <code>debayer_0_interface.yaml</code>) so that the output module (<code>top_sort_0_rtl</code>) properly connects the instance of this module to the newly generated memory subsystem.

After generating the two accelerators, it is also possible to combine them into a single macro-block that executes both of them in time multiplexing. The configuration file for this execution (<code>multiacc_config.yaml</code>) contains the following parameters:
```yaml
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
where each accelerator tag provides information on the corresponding files for the memory requirements, the compatibility graphs, and the module interfaces. Once Mnemosyne has been executed, the output Verilog file is structured as follows:
```verilog
module top_multiacc_rtl(...);
  [...]
  //accelerators
  sort_0_unisim_rtl sort_0_unisim_rtl_0 (...);
  debayer_0_unisim_rtl debayer_0_unisim_rtl_0 (...);
  //wrapper for buffers (B0_debayer_b)
  plm_unit__debayer_0_B0_debayer_b plm_unit__debayer_0_B0_debayer_b_0 (...);
  //wrapper for buffers (B0)
  plm_unit__sort_0_B0 plm_unit__sort_0_B0_0 (...);
  [...]
endmodule
```
where the two accelerator instances are connected to the generated PLM units. In addition, the <code>multiacc</code> accelerator also implements the logic to drive the accesses based on the given parameter value (i.e., input value <code>acc_id</code>).



