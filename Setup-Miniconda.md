# Install Miniconda and Bioconda
These are the steps to follow if you’d like to install Miniconda and bioconda on Phoenix or one of ACAD’s hosts. Miniconda is a Python-based package manager, and bioconda is a channel that contains hundreds of bioinformatics packages. This gives you access to many packages that are unavailable on Phoenix/ACAD1 & 2, as well as up-to-date versions.

To setup follow these steps:
1. Log into Phoenix or one of ACAD’s hosts and cd to your working directory (`/fast/users/$USER` on Phoenix, `/hpcfs/users/$USER` on HPC1 your localscratch folder on ACAD hosts)
2. Download the latest Miniconda installation script:
```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```
3. Run the installation script:
```bash
bash Miniconda3-latest-Linux-x86_64.sh
```
4. Follow the installation prompt, but: 
* when asked about the installation destination, specify your /fast directory on Phoenix (`/fast/users/$USER/.miniconda3`), your /hpcfs directory on HPC1 (`/hpcfs/users/$USER/.miniconda3`), or your localscratch folder on ACAD hosts (`/localscratch/mydirectory/.miniconda3`).
* answer `no` (default) to the question `Do you wish the installer to initialize Miniconda3
by running conda init?`
5. Add bioconda channel:
```bash
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
```
6. You are ready to go, you can now install the latest and greatest software, e.g.:
```bash
conda install -c bioconda fastp
```
