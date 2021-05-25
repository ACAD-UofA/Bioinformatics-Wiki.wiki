It is now possible to use GPU resources on Phoenix to run Beast2 analyses. Using GPU is usually 3-4x faster than CPU.

Below is an example sbatch script ```myScript.sh```:
```
#!/bin/bash

#SBATCH -p batch
#SBATCH -N 1                   #1 core (40 cpu, 80 cpu is hyperthreaded) is enough
#SBATCH -n 1                   #1 cpu is enough, all calculations are performed on the gpu
#SBATCH --gres=gpu:1           #1 gpu is enough. Note that gpu memory is limited to 16GB (CUDA error if saturated)
#SBATCH --time=1-12:00:00      #Set to relevant time in format D-HH:MM:SS
#SBATCH --qos=long             #if the run is longer than 48h
#SBATCH --mem=16GB             #max 16GB, which is the limit of the gpu memory

# Notification configuration
#SBATCH --mail-type=ALL
#SBATCH --mail-user=your.email@adelaide.edu.au

module purge
module load arch/skylake
module load Beast/2.6.4
module list

XML=input.xml

beast -beagle_GPU $XML

#Restart analysis with -resume if analysis hits timewall
#beast -resume -beagle_GPU $XML
```

Submit sbatch script to the slurm queue:
```
sbatch myScript.sh
```

Check slurm queue:
```
squeue -u $USER -l
```

Cancel job:
```
scancel <JOBID>
```