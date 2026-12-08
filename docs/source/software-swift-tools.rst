.. _software-swift-tools:

======================
Compiling and running SWIFT, HBT-HERONS and SOAP
======================

.. contents:: On this page
   :local:
   :depth: 2


SWIFT is a hydrodynamics and gravity code for astrophysics and cosmology, used widely within the ARI. Its code and documentation are available `here <http://swift.dur.ac.uk/>`_.


Compiling and running SWIFT/COLIBRE
===================================

Modules to load
--------------------

To compile and/or run SWIFT on either the ``epyc7k`` or ``epyc9k`` nodes (i.e. processor agnostic), load the following modules:

.. code-block:: node-agnostic

    module purge
    module load intel-oneapi-compilers/2025.3.2
    module load intel-tbb
    module load openmpi/5.0.9/intel-oneapi-compilers-2025.3.2/a-mc4ghdh
    module load metis/5.1.0/intel-oneapi-compilers-2025.3.2/a-p3mdotl
    module load gsl/2.8/intel-oneapi-compilers-2025.3.2/a-3u6nn6b
    module load fftw/3.3.10/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-ruypg6o
    module load hdf5/1.14.6/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-yagvvhx
    module load sundials/5.8.0/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-evskisp

and compile SWIFT on an ``epyc7k`` node (see :ref:`Compiling <swift-compile>`).

.. code-block:: bash
 
   srun --partition=nodes --constraint=epyc7k -c 8 --mem=8G --time=01:00:00 --pty bash

If you intend to restrict your job to the ``epyc9k`` nodes, you can compile directly on the login node. In this case, the following modules may yield better performance than the processor-agnostic modules above:

.. code-block:: epyc9k

    module purge
    module load intel-oneapi-compilers/2025.3.2
    module load intel-tbb
    module load openmpi/5.0.9/intel-oneapi-compilers-2025.3.2/a-wme4dry
    module load metis/5.1.0/intel-oneapi-compilers-2025.3.2/a-g3q5xiz
    module load sundials/5.8.0/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-xaant7e
    module load gsl/2.8/intel-oneapi-compilers-2025.3.2/a-khk6nt4
    module load fftw/3.3.10/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-3mlterz
    module load hdf5/1.14.6/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-he5rnib


.. _swift-compile:

Compiling
---------

.. important::

    If you wish to use SWIFT on any Prospero node, you must use the processor-agnostic modules above, and compile the code on an ``epyc7k`` (Apollo) node. To do this, start an :ref:`interactive session <interactive-jobs>` on an ``epyc7k`` node like so:

    .. code-block:: bash
    
        srun --partition=nodes --constraint=epyc7k -c 8 --mem=8G --time=01:00:00 --pty bash

    The examples below are set up for ``epyc9k`` (Cray) installation, but I will highlight what needs altering for processor-agnostic installation.

This is an example script for compiling SWIFT with the COLIBRE subgrid model:

.. code-block:: bash

    #!/bin/bash

    module purge

    # For optimal performance on epyc9k Cray nodes:
    module load intel-oneapi-compilers/2025.3.2
    module load intel-tbb
    module load openmpi/5.0.9/intel-oneapi-compilers-2025.3.2/a-wme4dry
    module load metis/5.1.0/intel-oneapi-compilers-2025.3.2/a-g3q5xiz
    module load sundials/5.8.0/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-xaant7e
    module load gsl/2.8/intel-oneapi-compilers-2025.3.2/a-khk6nt4
    module load fftw/3.3.10/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-3mlterz
    module load hdf5/1.14.6/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-he5rnib

    # For any node:
    # module load intel-oneapi-compilers/2025.3.2
    # module load intel-tbb
    # module load openmpi/5.0.9/intel-oneapi-compilers-2025.3.2/a-mc4ghdh
    # module load metis/5.1.0/intel-oneapi-compilers-2025.3.2/a-p3mdotl
    # module load gsl/2.8/intel-oneapi-compilers-2025.3.2/a-3u6nn6b
    # module load fftw/3.3.10/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-ruypg6o
    # module load hdf5/1.14.6/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-yagvvhx
    # module load sundials/5.8.0/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-evskisp

    # First we'll make a list of flags for the library linker, to use later.
    # These will point the compiler to all the libraries we just loaded with ``module load``.
    LDFLAGS="-fuse-ld=lld"  # Use LLVM's lld linker.
    for libdir in \
        "$INTEL_TBBDIR/lib64" \
        "$SUNDIALSDIR/lib64" \
        "$HDF5DIR/lib" \
        "$METISDIR/lib" \
        "$GSLDIR/lib" \
        "$FFTWDIR/lib"; do
        LDFLAGS+=" -Wl,-rpath,$libdir"
    done

    # Generate the ``configure`` script from ``configure.ac``, and Makefiles from ``Makefile.am``.
    # You only need to run this once, unless you change something in one of these files.
    ./autogen.sh

    # Configure SWIFT with the COLIBRE subgrid model. 
    # Depending on your choice of subgrid model, you may not need all of these options.
    ./configure \
        --with-subgrid=COLIBRE-CHIMES \
        --with-hydro=sphenix \
        --with-hydro-dimension=3 \
        --with-kernel=quartic-spline \
        --enable-gravitational-tidal-tensors \
        --with-stars-ghost-ntask=32 \
        --with-stars-self-ntask=32 \
        --with-number-of-SNIa-rays=8 \
        --with-number-of-SNII-rays=8 \
        --enable-compiler-warnings --disable-hand-vec --enable-ipo \
        --enable-mpi --enable-mpi-mesh-gravity \
        --with-tbbmalloc=$INTEL_TBBDIR/lib64 \
        --with-metis=$METISDIR \
        --with-sundials=$SUNDIALSDIR \
        --with-gsl=$GSLDIR \
        --with-fftw=$FFTWDIR \
        --with-hdf5=$HDF5BIN/h5pcc \
        CC=icx CFLAGS="-g" CPPFLAGS= CPP='icpx -E' \
        FC=ifort FCFLAGS='-O3 -march=core-avx2 -align array64byte -fma -ftz -fomit-frame-pointer --no-recursion' \
        LDFLAGS="$LDFLAGS" # pass in the LDFLAGS we made earlier

    # Compile the code.
    make clean
    make -j 8

Top tip: if you have successfully configured SWIFT before and need to change something, run the ``configure`` and ``make`` steps separately so that you can verify the code has configured correctly. If configuration fails, ``make`` will soldier on and compile the code with the old configuration, potentially causing confusion.

Running
-------

Below is an example ``sbatch`` script for running a SWIFT simulation. 

You will likely need to modify:

- Standard ``SBATCH`` parameters - partition choice, job name, locations for stdout (``-o``) and stderr (``-e``) files, and a time limit (``-t``)
- The required number of nodes, with ``--nodes``. This will be the main parameter you adjust to the size of your simulation, based on its memory requirements.

Depending on your choice of architecture (``epyc9k`` or ``epyc7k``), you will need to modify:

- The architecture constraint (``--constraint``). Always set this to a specific architecture to prevent jobs spanning multiple types.
- The number of CPUs per task, if using MPI. You will be using two tasks per node (see below), so set this to 64 on ``epyc9k`` nodes, and 32 on ``epyc7k`` nodes.
- The amount of memory per CPU (``--mem-per-cpu``). ``epyc7k`` nodes have 512 GB total memory and 64 cores, whereas ``epyc9k`` nodes have more memory (768 GB) but double the core count (128), meaning less memory per core. I have found that 5800M works well on ``epyc9k`` nodes, and ``7500M`` works well on ``epyc7k`` nodes.

Unless you know what you're doing, you should leave alone:

- The number of tasks per node. When running SWIFT over MPI, it is recommended to use one MPI rank per NUMA region, which on Prospero corresponds to a CPU socket. On all Prospero nodes, there are two sockets per node, so you should set ``--ntasks-per-node=2``. If you are not running with MPI, you can remove this line and change ``--cpus-per-task=<N/2>`` to ``-c <N>``, where ``N`` is the total number of CPU cores on your chosen node type (128 for ``epyc9k``, 64 for ``epyc7k``).
- Deactivation of multithreading (``--threads-per-core=1``). Cray nodes have two threads per core, but SWIFT does not take advantage of this.

.. code-block:: bash

    #!/bin/bash
    #SBATCH --partition=long
    #SBATCH --constraint=epyc9k # Cray node, use epyc7k for Apollo
    #SBATCH --job-name=colibre
    #SBATCH --nodes=4
    #SBATCH --ntasks-per-node=2
    #SBATCH --cpus-per-task=64
    #SBATCH --threads-per-core=1
    #SBATCH --mem-per-cpu=5800M
    #SBATCH -o ./logs/swift_%J.out
    #SBATCH -e ./logs/swift_%J.err
    #SBATCH -t 3-00:00:00

    # For optimal performance on epyc9k Cray nodes:
    module load intel-oneapi-compilers/2025.3.2
    module load intel-tbb
    module load openmpi/5.0.9/intel-oneapi-compilers-2025.3.2/a-wme4dry
    module load metis/5.1.0/intel-oneapi-compilers-2025.3.2/a-g3q5xiz
    module load sundials/5.8.0/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-xaant7e
    module load gsl/2.8/intel-oneapi-compilers-2025.3.2/a-khk6nt4
    module load fftw/3.3.10/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-3mlterz
    module load hdf5/1.14.6/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-he5rnib

    # For any node:
    # module load intel-oneapi-compilers/2025.3.2
    # module load intel-tbb
    # module load openmpi/5.0.9/intel-oneapi-compilers-2025.3.2/a-mc4ghdh
    # module load metis/5.1.0/intel-oneapi-compilers-2025.3.2/a-p3mdotl
    # module load gsl/2.8/intel-oneapi-compilers-2025.3.2/a-3u6nn6b
    # module load fftw/3.3.10/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-ruypg6o
    # module load hdf5/1.14.6/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-yagvvhx
    # module load sundials/5.8.0/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-evskisp

    # Define a couple of useful inputs that may be adjusted often.
    # This is the input parameter file for SWIFT.
    PARAMFILE="paramfile.yml"

    # Toggleable restart flag for the simulation
    RESTART=""
    # RESTART="--restart"

    # If you are using MPI:

    COLIBRE_EXEC_MPI="/path/to/your/swift/executable/swift_mpi"

    srun $COLIBRE_EXEC_MPI \
        --colibre --dust \
        --cosmology \
        --threads=$SLURM_CPUS_PER_TASK \
        --verbose=0 \
        --pin \
        $RESTART \
        $PARAMFILE

    # If you are NOT using MPI:

    # COLIBRE_EXEC="/path/to/your/swift/executable/swift"

    #$COLIBRE_EXEC \
    #    --colibre --dust \
    #    --cosmology \
    #    --threads=$SLURM_CPUS_PER_TASK \
    #    --verbose=0 \
    #    --pin \
    #    $RESTART \
    #    $PARAMFILE

.. important::

   You need to use ``srun`` rather than explicitly invoking MPI with
   ``mpirun -np $SLURM_NTASKS $COLIBRE_EXEC_MPI``. This is mandatory for
   SLURM to pass the correct configuration (which it gets from your
   ``#SBATCH`` directives) to the job.



Parallel h5py in python
=========================================================

The analysis tools for SWIFT simulations that we will install later depend on you having the Python module ``h5py`` installed
with parallel hdf5 enabled. Unfortunately, simply doing ``pip install h5py`` or ``conda install h5py`` will not work. We need 
to make the module use our built-in HDF5 installation.

.. note::

    For simplicity, and because you are installing ``h5py`` into a python environment that you may wish to use across multiple
    architectures, we will use the platform-agnostic modules here, and for the rest of the guide for HBT-HERONS and SOAP.

If you already have ``h5py`` installed, remove it (e.g. using ``pip uninstall``), then do:

.. code-block:: bash

    module purge
    module load intel-oneapi-compilers/2025.3.2

    # Platform-agnostic modules
    module load openmpi/5.0.9/intel-oneapi-compilers-2025.3.2/a-mc4ghdh
    module load hdf5/1.14.6/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-yagvvhx

    # Do some python initialisation if necessary, e.g. activate a conda environment or virtual environment

    # We first need to install mpi4py, if it was not already installed (with the correct openmpi module loaded)
    pip install --no-binary=mpi4py mpi4py

    # Now install h5py, compiling with mpicc and pointing pip to $HDF5DIR - this environment variable was set
    # when we loaded the HDF5 module above.
    CC="mpicc" HDF5_MPI="ON" HDF5_DIR=$HDF5DIR pip install --no-binary=h5py h5py --no-build-isolation





HBT-HERONS
=========================================================

HBT-HERONS is the structure finder used for the COLIBRE and FLAMINGO simulations.

Installation
-------

Installation is similar to the instructions on the HBT-HERONS website, with some small modifications to link the correct libraries.

First, clone the HBT-HERONS repository from GitHub, then do:

.. code-block:: bash

   module purge
   module load cmake
   module load intel-oneapi-compilers/2025.3.2
   module load intel-tbb

   # Platform-agnostic modules
   module load openmpi/5.0.9/intel-oneapi-compilers-2025.3.2/a-mc4ghdh
   module load hdf5/1.14.6/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-yagvvhx

   # Inside the HBT-HERONS directory you cloned from GitHub
   mkdir build && cd build
   cmake -DCMAKE_BUILD_RPATH="$GCC_RUNTIMEDIR/lib;$INTEL_TBBDIR/lib64" -DCMAKE_EXE_LINKER_FLAGS="-L$INTEL_TBBDIR/lib64 -Wl,--no-as-needed -ltbbmalloc_proxy -Wl,--as-needed" ../ 
   make -j 4


Running (under construction)
-------

- Configuration file
- Particle splitting submission script
- Halo finding submission script
- Quick job dispatch script



SOAP (under construction)
=========================================================

SOAP (Spherical Overdensity Aperture Processor)


.. SOAP can be installed as normal following the instructions in its docs.

