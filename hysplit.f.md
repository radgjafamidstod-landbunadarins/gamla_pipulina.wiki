# Description 

This programs makes fixed effects for seaon - herd - year. Does some checking of bin sizes. Program requires a bunch of parameters in the control section. 

## Input and output
Needs to know the number of animals in the pedigree, number of traits (in this case 3, since this is milk). Number of herds (which is calculated in  [codeherd.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/codeherd.f) and number of year classes. This has to be updated each time the program is run. It has a parameter that defines the minimum amount of herdmates that are considered legal (3).

Input: Rmain  
Output:  
* Rhydis.1st  
* Rhydis.2nd  
* Rhydis.3rd  
* Fixed.txt (this is a classification table I think)
