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

.. _swift-parallel-hdf5:

Parallel HDF5 in python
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


Running
-------

To run HBT-HERONS on a SWIFT simulation, you will need a configuration file. The following is an example file
for a COLIBRE simulation using distributed (multi-file) snapshots:

.. code-block::
    
    # Minimum working example configuration file to run on SWIFT simulations. Refer
    # to Example.conf (included with HBT-HERONS) to see a detailed listing and explanation of all possible options.

    [================================== FILE PATHS ================================]

    # Path to where the base folder of where the particle information is. For SWIFT
    # outputs, the FoF group information is also contained within the snapshot, so the 
    # paths should be the same.
    SnapshotPath snapshots
    HaloPath fof

    # Base name for the snapshot files, e.g. <SnapshotFileBase>_<snap_nr>.hdf5
    SnapshotFileBase colibre

    # Base name for the directories where snapshot subfiles are saved, if applicable.
    # For example, <SnapshotDirBase>_<snap_nr>/<SnapshotFileBase>_<snap_nr>.<subfile_nr>.hdf5
    # If there is only one file per snapshot, omit this option.
    SnapshotDirBase colibre

    # Where the catalogues will be saved.
    SubhaloPath HBT-HERONS

    # The minimum and maximum snapshot number of the simulation being analysed. If
    # 10 snapshots exist, and they are 0-indexed, the values would correspond to 0
    # and 9, respectively.
    MinSnapshotIndex 0
    MaxSnapshotIndex 127

    # Which subset of snapshots to analyse, if applicable. For example, if we only
    # want to analyse every second snapshot of a ten snapshot run: 1 3 5 7 9.
    # SnapshotIdList

    [=================================== FILE IO ==================================]

    # Tell HBT to use swift format
    SnapshotFormat  swiftsim
    GroupFileFormat swiftsim_particle_index

    [==================================== UNITS ===================================]

    # Read in directly from the SWIFT snapshot, and chosen so that the output 
    # catalogues have no factors of h.
    MassInMsunh  -1
    LengthInMpch -1
    VelInKmS     -1

    [================================ SIMULATION BOX ==============================]

    # Use periodic boundary conditions.
    PeriodicBoundaryOn 1

    # Read in directly from the SWIFT snapshot.
    BoxSize -1

    [=========================== GRAVITATIONAL SOFTENING ==========================]

    # The comoving and maximum physical softening length of dark matter particles.
    # Read in directly from the SWIFT snapshot.
    SofteningHalo -1
    MaxPhysicalSofteningHalo -1

If particles are able to split in your simulation (as in COLIBRE), HBT-HERONS needs to be made 
aware of this, as it is a history-based structure finder. This can be done by running a script included
with HBT-HERONS, using a submission script such as the following:

.. code-block:: bash

   #!/bin/bash

    #SBATCH --ntasks 1
    #SBATCH --cpus-per-task=16
    #SBATCH --mem-per-cpu=5800M
    #SBATCH -J split
    #SBATCH -o HBT-HERONS/ParticleSplits/logs/hbt_job_%A_%a.out
    #SBATCH -p nodes
    #SBATCH -t 24:00:00

    # Load platform agnostic modules
    module purge
    module load intel-oneapi-compilers/2025.3.2
    module load openmpi/5.0.9/intel-oneapi-compilers-2025.3.2/a-mc4ghdh
    module load hdf5/1.14.6/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-yagvvhx

    # This script should be run as a job array, where the array index is the snapshot number to process,
    # i.e. sbatch --array=0-127%16 run_part_splitting.sh
    # We will implement this into a pipeline later.
    snapnum=`printf '%04d' ${SLURM_ARRAY_TASK_ID}`

    # Filepaths to your config file and the particle splitting script.
    # You will need to update these to your own filepaths.
    HBT_conf="./HBT-HERONS/HBT.conf"
    HBT_split="/path/to/your/HBT-HERONS/toolbox/swiftsim/particle_splitting/generate_splitting_information.py"

    # Make directories to store the results in. 
    # It is recommended to run this script in your simulation's directory.
    # We will handle this in a later example script.
    mkdir -p "./HBT-HERONS/ParticleSplits"
    mkdir -p "./HBT-HERONS/ParticleSplits/logs"

    # Depending on your Python configuration, you may need to specify exactly which python executable to use here.
    PYTHON_EXEC="/path/to/your/python"

    # Run the code with srun, so that the job resources are correctly passed to mpi4py.
    srun $PYTHON_EXEC -u -m mpi4py ${HBT_split} ${HBT_conf} ${snapnum}

Depending on your simulation, you may need to adjust the resources required for the job. This script is not particularly
resource-intensive, so the default configuration here will likely work fine for you. The script is MPI-parallelised; the
``--cpus-per-task`` and ``--mem-per-cpu`` settings are to ensure that each task has sufficient memory.

The next step is to run the structure finding algorithm itself:

.. code-block:: bash

    #!/bin/bash

    #SBATCH --ntasks 2
    #SBATCH --cpus-per-task=32
    #SBATCH --constraint=epyc7k # Apollo
    #SBATCH --mem-per-cpu=7500M
    #SBATCH -J hbt
    #SBATCH -o HBT-HERONS/logs/hbt_job_%j.out
    #SBATCH -p nodes
    #SBATCH -t 24:00:00

    # Load platform agnostic modules
    module purge
    module load cmake
    module load intel-tbb
    module load openmpi/5.0.9/intel-oneapi-compilers-2025.3.2/a-mc4ghdh
    module load hdf5/1.14.6/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-yagvvhx

    # HBT-HERONS must be run sequentially, one snapshot after the next (as it's a history-based finder)
    # It therefore cannot be run as a job array! Instead we specify the start and end snapshot as command line arguments.
    start_snapshot=$1
    end_snapshot=$2

    # Filepaths to your config file and the HBT executable.
    # You will need to update these to your own filepaths.
    HBT_conf="./HBT-HERONS/HBT_chunked_snaps.conf"
    HBT_executable="/path/to/your/HBT-HERONS/build/HBT"

    # Make the required directories
    mkdir -p "./HBT-HERONS/logs"

    # HBT-HERONS is OpenMP parallelised within each MPI rank. Pass the number of CPUs per task here.
    export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK

    srun "${HBT_executable}" ${HBT_conf} ${start_snapshot} ${end_snapshot}

HBT jobs are configured in the same way as a SWIFT simulation - set one task per NUMA region (i.e. 2 per node), then set
``--cpus-per-task`` to half the total number of CPUs on the node, and set ``--mem-per-cpu`` accordingly.

.. important::

    When new haloes are defined by HBT-HERONS, they are given an ID that will not be the same on repeated runs.
    If you re-run the halo finding on a snapshot, you must then re-run all subsequent snapshots to propagate this
    change forward in time.

To simplify the process of running HBT-HERONS, a simple pipeline script can dispatch both of the above steps and place
the results in your simulation directory:

.. code-block:: bash

    #!/bin/bash

    # Set this to the directory for your simulation
    sim_dir="/path/to/your/simulation"

    # Set this to the directory containing the above two scripts and your config file
    hbt_dir="/path/to/your/HBT-HERONS/scripts"

    # Set these to the range of snapshot numbers you wish to process
    snap_start="0"
    snap_end="127"

    # Make the HBT-HERONS directory in your simulation directory, and move the HBT-HERONS scripts there
    mkdir -p ${sim_dir}/HBT-HERONS
    cp -f ${sim_dir}/HBT.conf ${sim_dir}/HBT-HERONS/
    cp -f ${sim_dir}/run_part_splitting.sh ${sim_dir}/HBT-HERONS/
    cp -f ${sim_dir}/run_HBT.sh ${sim_dir}/HBT-HERONS/

    # Now we'll go to the simulation directory
    cd ${sim_dir}

    # Submit the particle splitting job array, returning the job ID so that we can set it as a dependency for the halo finding step
    split_job_id=$(sbatch --parsable --array=${snap_start}-${snap_end} HBT-HERONS/run_part_splitting.sh)

    # Submit the halo finding job, with a dependency on the particle splitting job.
    sbatch --dependency=afterok:${split_job_id} HBT-HERONS/run_HBT.sh ${snap_start} ${snap_end}


SOAP
=========================================================

SOAP (Spherical Overdensity Aperture Processor) is a tool used to produce catalogues of halo and galaxy properties from SWIFT simulations.
Here we will use it to perform several key tasks:
- Calculating "group membership" - this produces membership files that index, in the same order as the snapshot files, which HBT-HERONS halo particles are bound to
- Calculating halo properties - this produces catalogues containing many galaxy and halo properties, in many different apertures, for your simulation
- Making a virtual snapshot file that combines your simulation snapshot files with the membership files, for use with e.g. ``SWIFTGalaxy``.


Installation
-------

SOAP is a python package, so installation is simple provided you have installed the :ref:`parallel version of h5py <swift-parallel-hdf5>` into your python environment.
Simply `clone SOAP from GitHub <https://github.com/SWIFTSIM/SOAP/tree/master>`_, enter the directory, and then install with ``pip``:

.. code-block:: bash

    module purge
    # Platform-agnostic modules
    module load intel-oneapi-compilers/2025.3.2
    module load openmpi/5.0.9/intel-oneapi-compilers-2025.3.2/a-mc4ghdh
    module load hdf5/1.14.6/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-yagvvhx

    # If necessary activate the relevant Python environment here

    # Install in editable mode with the -e flag
    pip install -e .

Running
-------

To run SOAP, you will first need a parameter file. These are too lengthy to include here - you can find examples for 
your simulation `here <https://github.com/SWIFTSIM/SOAP/tree/master/parameter_files>`_.
You will need to edit the various file paths and directories at the top of the config file to match your setup. For compatibility with the
rest of this guide, these fields should look like:

.. code-block:: yml

    # Values in this section are substituted into the later sections
    Parameters:
    sim_dir: "/parent/path/to/your/simulations"
    output_dir: "SOAP-HBT"
    scratch_dir: "SOAP-HBT/SOAP-tmp"

    # Location of the Swift snapshots:
    Snapshots:
    # Use {snap_nr:04d} for the snapshot number and {file_nr} for the file number.
    filename: "{sim_dir}/{sim_name}/snapshots/colibre_{snap_nr:04d}/colibre_{snap_nr:04d}.{file_nr}.hdf5"

    # Which halo finder we're using, and base name for halo finder output files
    HaloFinder:
    type: HBTplus # even if you're using HBT-HERONS this should still be set to HBTplus
    filename: "{sim_dir}/{sim_name}/HBT-HERONS/{snap_nr:03d}/SubSnap_{snap_nr:03d}"

    GroupMembership:
    # Where to write the group membership files
    filename: "{sim_dir}/{sim_name}/{output_dir}/membership_{snap_nr:04d}/membership_{snap_nr:04d}.{file_nr}.hdf5"

    HaloProperties:
    # Where to write the halo properties file
    filename: "{sim_dir}/{sim_name}/{output_dir}/halo_properties_{snap_nr:04d}.hdf5"
    # Where to write temporary chunk output
    chunk_dir: "{sim_dir}/{sim_name}/{scratch_dir}/{halo_finder}/"


The three tasks listed above can be achieved using the following ``sbatch`` script:

.. code-block:: bash

    #!/bin/bash

    #SBATCH -p nodes
    #SBATCH --constraint=epyc7k # Apollo
    #SBATCH --nodes=8
    #SBATCH --ntasks-per-node=64
    #SBATCH --cpus-per-task=1
    #SBATCH --mem-per-cpu=7500M
    #SBATCH -J soap
    #SBATCH -o ./logs/soap_%A_%a.out
    #SBATCH --exclusive
    #SBATCH -t 24:00:00

    # Load platform agnostic modules
    module purge
    module load cmake
    module load intel-tbb
    module load openmpi/5.0.9/intel-oneapi-compilers-2025.3.2/a-mc4ghdh
    module load hdf5/1.14.6/intel-oneapi-compilers-2025.3.2/openmpi-5.0.9/a-yagvvhx

    # point to the correct version of python, if necessary
    export PYTHON_EXEC="/path/to/your/python"

    # Your simulation directory will be specified by {sim_dir}/{sim_name}, where sim_dir came from your paramfile.
    sim_name=$1

    # SOAP can be run as a job array. The number in the job array is used as the snapshot number
    # So, to run SOAP on snapshot 127 you would do sbatch --array=127 run_soap.sh sim_name (where run_soap.sh is the name of this script)
    snap_nr=${SLURM_ARRAY_TASK_ID}
    snapnum=`printf '%04d' ${snap_nr}`

    # Point to the location where you cloned SOAP, and your parameter file
    soap_dir="/path/to/your/SOAP"
    param_file="/path/to/your/SOAP_paramfile.yml"

    # How many chunks to split the simulation into for processing. The recommendation is to adjust this so that
    # one chunk fills one compute node. This job will use 8 nodes, so we set the number of chunks to 8.
    # The work done on each chunk is MPI-parallel, with one task per CPU on the node.
    chunks="8"

    # Run group membership
    srun $PYTHON_EXEC -u -m mpi4py \
        ${soap_dir}/SOAP/group_membership.py \
        ${param_file} \
        --sim-name=${sim_name} --snap-nr=${snapnum}

    # Run halo properties
    srun $PYTHON_EXEC -u -m mpi4py \
        ${soap_dir}/SOAP/compute_halo_properties.py \
        ${param_file} \
        --sim-name=${sim_name} --snap-nr=${snapnum} \
        --chunks=${chunks} 

    # Make the virtual snapshot file (see below)
    ./make_virtual.sh ${sim_name} ${snapnum}

The final step - making the virtual snapshot file, requires another script. This is an example for a COLIBRE simulation:

.. code-block:: bash

    #!/bin/bash

    # Set run information
    sim_name=$1
    snap_nr=$2
    snapnum=`printf '%04d' ${snap_nr}`

    # SOAP run settings
    soap_dir="/path/to/your/SOAP"
    sim_dir="/sim_dir/from/your/SOAP/paramfile/${sim_name}/"

    # If you don't have chunked snapshots
    # snapshot_file=${sim_dir}"/snapshots/snapshot_{snap_nr:04}.hdf5"
    # membership_file=${sim_dir}"/SOAP-HBT/membership_{snap_nr:04}.hdf5"

    # If you DO have chunked snapshots
    snapshot_file=${sim_dir}"/snapshots/colibre_{snap_nr:04}/colibre_{snap_nr:04}.hdf5"
    membership_file=${sim_dir}"/SOAP-HBT/membership_{snap_nr:04}/membership_{snap_nr:04}.{file_nr}.hdf5"

    virtual_output=${sim_dir}"/SOAP-HBT/colibre_with_SOAP_membership_{snap_nr:04}.hdf5"

    # Point to the correct version of python if necessary
    export PYTHON_EXEC="/path/to/your/python"

    $PYTHON_EXEC -u ${soap_dir}/SOAP/compression/make_virtual_snapshot.py \
        --virtual-snapshot ${snapshot_file} \
        --auxiliary-snapshots ${membership_file} \
        --output-file ${virtual_output} \
        --snap-nr ${snap_nr}
