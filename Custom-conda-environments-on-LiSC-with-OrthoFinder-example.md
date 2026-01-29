Steps taken to build a custom conda environment according to LiSC's preferred method. In this example, we will build an environment to install OrthoFinder. 

Load the conda module on LiSC  
`module load Conda/Miniforge3`

Set the location you will be storing your custom conda environments and give your future environment a name. The location you keep the conda environments needs to be in the '/lisc/data/scratch' file system.  
   `HOME=/lisc/data/scratch/botany/<your_project_directory>`  
`ENVIR=<the_name_for_your_env>`

_This step only needs to be done when you are configuring the .condarc file._
1. Make a few directories that we will work within. See the next section for the explanation of why we did this. TDB opted to generate a directory dedicated to conda under his personal directory in the /botany group. This way it is easily located and accessed.

For example:  
 `/lisc/data/scratch/botany/TBuchloh_WickettLab/conda/conda-envs` (this directory needs to be established before you configure the .condarc file)  
`mkdir -p $HOME/conda/conda-envs`  
`mkdir -p $HOME/conda/conda-pkgs`  

_This step only needs to be done when you are configuring the .condarc file._

Every user on LiSC has a .condarc file in their home directory which needs to be modified. 

The following code will configure conda for the user and tell conda where to store environments and packages (in the directories we created). 
This way you control where they go (e.g., /scratch) and know where to get your custom environments in the future.  
`conda config --add envs_dirs $HOME/conda/conda-envs`  
`conda config --add pkgs_dirs $HOME/conda/conda-pkgs`  
`conda config --add channels conda-forge`  
`conda config --set channel_priority strict`  

Create your conda environment by specifying the path to the /conda-envs directory  
`conda create -p $HOME/conda/conda-envs/$ENVIR -c conda-forge -c bioconda python=3.12`  

Check that it worked. You should see a long list of environments and your own at the top of the list with your specified path.  
`conda envs list`  
You now have a dedicated environment where you can install software (e.g., orthofinder).   

Activate the environment one of two ways:  
- One way is with the full path to the environment's location (this is more appropriate if you are trying to use someone else's environment located in an odd place):  
`conda activate $HOME/conda/conda-envs/$ENVIR`  

- The simpler way (for when you are using your own environments) is just with the name:  
`conda activate $ENVIR`  

Install packages from bioconda (e.g., orthofinder) using 'conda install <packages>'  
`conda install bioconda::orthofinder`  

Save environment YAML  
`mkdir -p $HOME/conda/conda_ymls/`  
`conda env export > $HOME/conda/conda_ymls/$ENVIR.yml`  

----
Use this to rebuild conda env if you delete the environment:  
`module load Conda/Miniforge3`  
`conda env create -f $HOME/conda/conda_ymls/$ENVIR.yml`  

---
_Author: Thomas Buchloh_