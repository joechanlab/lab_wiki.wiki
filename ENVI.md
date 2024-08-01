# Installation

```bash
conda create -n ENVI
conda activate ENVI
conda install -c conda-forge mamba
mamba install jaxlib=*=*cuda* jax=0.4.28 cuda-nvcc -c conda-forge -c nvidia # see *
pip install -e /usersoftware/chanj3/ENVI
````

* There is a recent bug for jax=0.4.31 that prevents the use of CUDA: https://github.com/google/jax/issues/18032#issuecomment-2259383091