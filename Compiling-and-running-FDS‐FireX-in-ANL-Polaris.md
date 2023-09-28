Polaris is a Cray AMD-NVIDIA cluster at Argonne National Laboratory. The machine documentation is here:

https://docs.alcf.anl.gov/polaris/getting-started/

Here are some instructions to get started with FDS-FireX in Polaris:

- ​Login to Polaris.

- ​Make your Firemodels_fork dir and clone your fds repo.

- ​Checkout the FireX branch : https://github.com/marcosvanella/fds/tree/FireX
$git checkout FireX

- ​Go to fds/Build/mpich_gnu_polaris and follow the README file to setup your environment, compile PETSc, and fds.

- ​Go to fds/Verification/GPU_Tests and follow the header notes on pbs_script.sh to submit a simple case.

Some things to take into account:

- To Define Resource sets associated to a GPU for PETSc solution avoiding several MPI processes GPU over subscription set the
  environment variable **FDS_RANKS_PER_GPU** equal to MPI processes per GPU you have in your run.

- How many node-hours we have left in our allocation:
$sbank-list-allocations
 

- ​How much disk space we have:

    In /home/youruser: $myquota

    In run directories: $myprojectquotas


The filesystem for big jobs is grand, we have the following directory options to run cases there:

/grand/CampSwift/ or /lus/grand/projects/CampSwift/

https://docs.alcf.anl.gov/data-management/filesystem-and-storage/file-systems/