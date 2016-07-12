The following has been tested on Ubuntu 14.04LTS and 15.04.

1. installing dependencies

        sudo apt-get install build-essential git llvm-3.5 clang-3.5 zlib1g-dev libedit-dev libpng-dev

2. downloading codebase

        git clone git@github.com:jingpu/Halide-HLS.git

3. setting path to LLVM 3.5 and Clang 3.5 (also work with LLVM 3.6)

        export LLVM_CONFIG=/usr/lib/llvm-3.5/bin/llvm-config
        export CLANG=/usr/lib/llvm-3.5/bin/clang

4. building Halide

        cd [path to Halide-HLS]
        make -j4

    
