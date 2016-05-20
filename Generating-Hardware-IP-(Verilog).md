There are several examples in `Halide-HLS/apps/hls_examples`. They have similar file structure and can be built with the `make` command. 

1. generating hardware accelerator design.

        make pipeline_hls.cpp

    The DUT (design under test) is HLS-synthesizeable C source `hls_target.cpp`, which can be synthesized to Verilog using Vivado HLS compiler.


2. setting path to Vivado HLS installation, since the HLS C simulation requires header files from Vivado HLS. The default path has been set to `/cad/xilinx/vivado/2015.4/Vivado_HLS/2015.4`, which works on `kiwi` and some other research servers at Stanford. Use the following command to change the installation path to other location.

        export AUTOPILOT_ROOT=[path to Vivado HLS]

3. Running HLS C simulation. The simulation verifies the functionality of HLS C design by checking the outputs with the Halide CPU implementation.

        make out.png

4. Synthesizing HLS C with Vivado HLS (tested on version 2015.4)

        make run_hls

5. Analyzing HLS results using Vivado HLS GUI

        vivado_hls -p hls_prj
