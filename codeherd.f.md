## Notes on program - KG   
This should be substantially simplified. The code is quite complex to do a simple thing. It puts a integer for a fixed effect for farm ID where the record is made, running from 1: number of herds (1374 as of january 2021).  
## Brief description of the program
According to the documentation in the function. This function does the following: 
1. reads as input the output from preppaprod.f (Wxx0)    
2. sorts the data on farm ID and writes that output to disc (output Wxx1)
3. Reads Wxx1 from disc and makes codes for herds  
4. Writes output Wxx2, I believe it is the same as in preppaprod.f - but with integers 1:1374 for farm numbers. 

## Detailed description

`call exec('sort -n +0.10 -0.17 /home/elsa/Kyr/mjolk/vinnsla/Wxx0 -o/home/elsa/Kyr/mjolk/vinnsla/Wxx1') `
1. First bit reads the file from `preppaprod.f`, sorts it and saves the sorted file to disc. It calls sort from unix CMD and numerically sorts. sort takes in the whole line as sort key - year of birth is first so the output is sorted by year of birth. **Have no clue what these +0.10 and -0.17 mean on the sort command..**
2. Second bit opens Wxx1, the sorted file from 1. This is defined as ny, a long vector with 40 witdh. The variables of interest are ny(3) = birthfarm of animal i and ny(13) = farm ID where the record is made.
* Point of this function is to make a simple variable for herds. It seems to overwrite the elements in Wxx1 which store the ID of the herd where the observation is made.
 * This is a strange function, it is not a loop. It has a control flow in the read statement, which points it to a line below which prints into the terminal the number of herds (ih1).  However in many years it definetly runs lines above, which check if the birthfarm ID is greater than the number of herds (ih1), in which case it updates the number of herds (ih1+1) and changes the id of farm where the record is made to match the current maximum number of herds. 

## Structure of Wxx2
`  239 format(i6,3(i4,i7,i4),i1,i6,i4,12i2,9i5,6i4)` This is the structure of Rmain. it has 40 columns. It seems to be that the last six columns from Wxx0 are dropped. These are the month and year of calving of lactations 1:3. It would make sense as the codes have been registered and these values are not needed downstream. 