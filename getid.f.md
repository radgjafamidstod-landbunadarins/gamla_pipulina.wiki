## Description
This program seems to check if all the animals in the observation file have parents in the pedigree.
Not necessary in current form since DMU trace will do this. There will be however be necessary to decide on what to do with animals who have not records for parents. I cannot remember how DMU handles this. 

It builds the pedigree with the running IDs defined in the earlier step, codeid (or codeidNYR in case of conformation traits). It uses a search function (binsok) to find the row number of the parent in the observation file and then puts that running ID as sire for its offspring. Its not a bad way to do it and probably can be adapted for use in new pipeline. Can be run paralell I think, although it would need to be carefully constructed as each ring of the loop writes to file.

This programs defines and calls binsok, same function as in preppaprod.f. Not a good setup to have it in two places.  
The program builds the pedigree, with the running IDs. The input file, Rmain has all the needed information for this. 

Input: Rmain, 
Output: ped.txt  