## Notes on program - KG   
## Brief description of the program
According to the documentation in the function. This function does the following: 
1. reads as input the output from preppaprod.f (Wxx0)   
2. sorts the data on farm ID and writes that output to disc (output Wxx1)
3. Reads Wxx1 from disc and makes codes for herds  

## Detailed description

`call exec('sort -n +0.10 -0.17 /home/elsa/Kyr/mjolk/vinnsla/Wxx0 -o/home/elsa/Kyr/mjolk/vinnsla/Wxx1') `
1. First bit reads the file from `preppaprod.f`, sorts it and saves the sorted file to disc. It calls sort from unix CMD and numerically sorts. sort takes in the whole line as sort key - year of birth is first so the output is sorted by year of birth. **Have no clue what these +0.10 and -0.17 mean on the sort command..**
2. Second bit opens Wxx1, the sorted file from 1. This is defined as ny, a long vector with 40 witdh. The variables of interest are ny(3) and ny(13). It is non trivial to figure out which number this refers to. As it is not clear in the preppaprod.f file how the format is defined. 