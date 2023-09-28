
This is similar to Polaris, but instead of using MPICH it is an IBM system that uses Spectrum-MPI (their MPI distribution based on OpenMPI). The submission system is IBM LSF so submission scripts and commands change. The summit user guide is here:

https://docs.olcf.ornl.gov/systems/summit_user_guide.html#

Note the IBM Power9 compute nodes arrangement (2 CPU chips, 22 Phys cores per CPU chip, 6 GPU per node), different from the Cray AMD nodes (1 CPU chip, 32 Phys cores, 4 GPU) in Polaris.

 Same procedure as before to compile and run in Polaris:

- ​Login to Summit.

- ​Make your Firemodels_fork dir and clone your fds repo.

- ​Checkout the FireX branch : https://github.com/marcosvanella/fds/tree/FireX
$git checkout FireX

- ​Go to fds/Build/smpi_gnu_summit and follow the README file to setup your environment, compile PETSc, and fds. Note modules and config flags are different than polaris. Also in the README there are instructions to deal with 16 Byte reals definition bug in the compiler.

- ​Go to fds/Verification/GPU_Tests and follow the header notes on jsm_script.lsf to submit a simple case. Submission in Summit is based on their "resource set" concept. A resource set can comprise a number of CPU cores, GPUs within a node. Say the 2 CPUS and 6 GPU can be divided into, 6 resource sets with 7 CPU cores and 1 GPU each, etc.). Resource sets can in turn be used in many ways. Search for "jsrun" in the user guide.

Note you cannot submit cases in your home. You have to go to the scratch dirs:

    Project : /gpfs/alpine/geo149/scratch/"YOUR_USER"
    World (everyone can see it, including people outside of the project) : /gpfs/alpine/geo149/world-shared/

These directories have a 90 day purge policy (https://docs.olcf.ornl.gov/accounts/olcf_policy_guide.html#data-use).

Also Note:

- To Define Resource sets associated to a GPU for PETSc solution avoiding several MPI processes GPU over subscription set the
  environment variable **FDS_RANKS_PER_GPU** equal to MPI processes per GPU you have in your run.

Accounting:

    User home disk quota:
    $quota -sQ

    - Project quota : didn't find it.

    - Hours left in the account:
     $showusage
