## Description
This program seems to check if all the animals in the observation file have parents in the pedigree. Not necessary in current form since DMU trace will do this. There will be however be necessary to decide on what to do with animals who have not records for parents. I cannot remember how DMU handles this. 

This programs defines and calls binsok, same function as in preppaprod.f. Not a good setup to have it in two places.  
The program builds the pedigree, with the running IDs. The input file, Rmain has all the needed information for this. 

Input: Rmain, 
Output: ped.txt  