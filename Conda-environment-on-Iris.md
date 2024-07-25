Shared conda environment is available at `/usersoftware/chanj3`. Currently available environments include: 
* `nextflow`: [nf-core documentation](https://nf-co.re/docs/usage/getting_started/installation)
* `xenium`: [10x documentation](https://www.10xgenomics.com/analysis-guides/performing-3d-nucleus-segmentation-with-cellpose-and-generating-a-feature-cell-matrix)
* `sopa`: [sopa documentation](https://gustaveroussy.github.io/sopa/getting_started/)

## Activate the environment
```bash
module load anaconda
conda activate /usersoftware/chanj3/<env_name>
```

## Create an environment
```bash
conda create --prefix /usersoftware/chanj3/<env_name>
```

## Register the python kernel to Jupyter
```bash
conda install ipykernel
python -m ipykernel install --user --name "<name>" --display-name "<Display Name>"
```