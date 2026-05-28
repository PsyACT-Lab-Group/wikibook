# Running on Power

This guide covers basic setup and job submission on Power for lab members.

## Directories

Your working directory should usually be:

```bash
/miridan-data/$USER
```

Use this location for data, environments, and job output so you do not run into home-directory quota limits.

## Creating a Mamba environment

Start by installing Miniconda in your data directory:

```bash
cd /miridan-data/$USER/
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O miniconda.sh
bash miniconda.sh -b -p /miridan-data/$USER/conda
```

Install Mamba:

```bash
conda install conda-forge::mamba
```

Create an environment:

```bash
mamba create -n ENV_NAME
```

To create an environment from a configuration file:

```bash
mamba env create --prefix /miridan-data/$USER/conda-envs/ENV_NAME --file environment.yml
```

Example `environment.yml`:

```yaml
name: jupyter-scanpy
channels:
  - conda-forge
  - defaults

dependencies:
  - python=3.10
  - anndata=0.11.3
  - scanpy=1.11.0
  - jupyter=1.1.1
  - jupyterlab=4.3.5
  - ipykernel=6.29.5
  - ipywidgets=8.1.5
  - matplotlib=3.10.0
  - seaborn=0.13.2
  - pandas=2.2.3
  - numpy=2.1.3
  - scipy=1.15.2
  - scikit-learn=1.5.2
  - statsmodels=0.14.4
  - umap-learn=0.5.7
  - h5py=3.13.0
  - tqdm=4.67.1
  - pip
  - pip:
      - pydeseq2==0.5.0
      - gseapy==1.1.6
      - venn==0.1.3
```

Activate the environment:

```bash
mamba activate ENV_NAME
```

## Troubleshooting Mamba paths

If Mamba is not using the right directories, edit `~/.condarc`:

```bash
vim ~/.condarc
```

Use paths under `/miridan-data/$USER`:

```yaml
envs_dirs:
  - /miridan-data/$USER/conda-envs
  - ~/.conda/envs

pkgs_dirs:
  - /miridan-data/$USER/mamba-cache/pkgs

channels:
  - conda-forge
  - defaults

add_anaconda_token: false
show_channel_urls: true
```

Add your Conda installation to `~/.bashrc` if needed:

```bash
export PATH="/miridan-data/$USER/conda/bin:$PATH"
```

## Sending jobs

TAU's general Slurm job-submission guide is available [here](https://hpcguide.tau.ac.il/index.php?title=Submitting_a_job_to_a_slurm_queue).

### Running Jupyter notebooks

Create a batch script named `jupyter.sh`:

```bash
#!/bin/bash
#SBATCH --partition=gpu-miridan-pool
#SBATCH --qos=owner
#SBATCH --gres=gpu:0
#SBATCH --output=/miridan-data/$USER/jobs_output/%j.out
#SBATCH --error=/miridan-data/$USER/jobs_output/%j.err
#SBATCH --time=1-00:00:00

module load mamba/mamba-1.5.8
mamba activate /miridan-data/$USER/conda-envs/ENV_NAME
cd /miridan-data/$USER

mkdir -p /miridan-data/$USER/jobs_output
PORT=$(shuf -i 8000-8080 -n 1)

jupyter lab --no-browser --ip=0.0.0.0 --port=$PORT 2>&1 | grep -m2 "$(hostname)" | sed -e 's/'"$(hostname)"'/'"$(ip -o -4 addr show | grep '132.66' | awk '{print $4}' | cut -d'/' -f1)"'/g' | sed '2!d'

wait
```

Submit the job:

```bash
sbatch jupyter.sh
```

The job prints errors and output, including the Jupyter notebook URL, into files named with the job ID in the `jobs_output` directory.

## Useful commands

- `squeue -u $USER`: list all jobs your user is running.
- `scancel JOB_ID`: stop a job.

