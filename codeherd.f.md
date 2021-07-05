According to the documentation in the function. This function does the following: 
1. reads as input the output from preppaprod.f (Wxx0)
2. sorts the data on farm ID (output Wxx1)
3. joins new data to old ? to new file - writes to disc

`call exec('sort -n +0.10 -0.17 /home/elsa/Kyr/mjolk/vinnsla/Wxx0 -o/home/elsa/Kyr/mjolk/vinnsla/Wxx1') `

It calls sort from unix CMD and numerically sorts. I assume it runs on the first column of the input, which is the ID of the individual, so it arranges records by date of birth. **Have no clue what these +0.1 and -0.17 mean on the sort command..**
