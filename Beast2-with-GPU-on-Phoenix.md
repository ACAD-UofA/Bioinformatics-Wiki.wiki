It is possible to use GPU resources on Phoenix to run Beast2 analyses with Beagle. Using GPU could be 3-4x faster than CPU depending on the number of partitions and patterns. 

If you read the [Beast2 webpage about CPU vs GPU performance](https://beast.community/performance) (especially the table at the bottom of the page), be aware that Beagle3 is available on Phoenix and outperforms Beagle2 when analysing multiple data partitions in parallel on one single GPU. It is therefore recommended to test your Beast2 run with -beagle_GPU or -beagle_SSE and select the number of threads and instances and the combination of CPU/GPU (-beagle_order) that suit your data.

Below is an example sbatch script ```myScript.sh```:
```
#!/bin/bash

#SBATCH -p batch
#SBATCH -N 1                   #1 core (40 CPU, 80 CPU when hyperthreaded) is enough
#SBATCH -n 1                   #1 CPU is enough, all calculations are performed on the gpu
#SBATCH --gres=gpu:1           #1 GPU is enough. Note that GPU memory is limited to 16GB (CUDA error if saturated)
#SBATCH --time=1-12:00:00      #Set to relevant time in format D-HH:MM:SS
#SBATCH --qos=long             #if the run is longer than 48h
#SBATCH --mem=16GB             #max 16GB, which is the limit of the GPU memory

# Notification configuration
#SBATCH --mail-type=ALL
#SBATCH --mail-user=first.last@adelaide.edu.au

module purge
module load arch/skylake
module load Beast/2.6.4
module list

XML=input.xml

beast -beagle_GPU -threads 1 -instances 1 $XML

#Restart analysis with -resume if the analysis hits the timewall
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