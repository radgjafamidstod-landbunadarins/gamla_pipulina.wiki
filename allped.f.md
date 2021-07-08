## Description  
This program traces the pedigree.  It checks if all animals in the pedigree are in the observation file from Huppa. If they are not, it adds a line to the observation file with zeroes (since they have no observations) in order for the program that calculates EBV does this for ancestors of animals.  

**I think the program in its entirety can be safely thrown out in the new pipeline** - since DMU trace will do all of this (prune the pedigree to informative individuals) and DMU gives solutions for animals without records (I think). The point of this program is to explode the observation file with animals from the pedigree - so it gets solutions for ancestors.   

**It also drops the first column of Wxx1 (which had the i from preppaped)**
