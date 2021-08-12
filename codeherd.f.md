[codeherd.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/blob/main/codeherd.f)

## Notes on program - KG   
This should be substantially simplified. The code is quite complex to do a simple thing. It puts a integer for a fixed effect for farm ID where the record is made, running from 1: number of herds (1374 as of january 2021).  
## Brief description of the program
According to the documentation in the function. This function does the following: 
1. reads as input the output from preppaprod.f (Wxx0)    
2. sorts the data on farm ID and writes that output to disc (output Wxx1)
3. Reads Wxx1 from disc and makes codes for herds, writes output as Wxx2, drops last 6 columns, otherwise same structure as Wxx0  
4. reads input Wxx2 - sorts, deletes Wxx1, and saves as **Wxx1**

## Detailed description

`call exec('sort -n +0.10 -0.17 /home/elsa/Kyr/mjolk/vinnsla/Wxx0 -o/home/elsa/Kyr/mjolk/vinnsla/Wxx1') `
1. First bit reads the file from `preppaprod.f`, sorts it and saves the sorted file to disc. It calls sort from unix CMD and numerically sorts. sort takes in the whole line as sort key - year of birth is first so the output is sorted by year of birth. **Have no clue what these +0.10 and -0.17 mean on the sort command..**  The `call exec` is the reason for why the programs wont compile on modern compilers. As this exec is a custom c command to use linux to sort. Should be handled differently as this is a recipe for problems.  
2. Second part opens Wxx1 and puts in new codes for the farms (integer of length 4) 

```fortran  
123 read(10,239,end=199)ny
        if(ny(3).gt.lasth)then
          ih1=ih1+1
          lasth=ny(3)
          print *,'New herd: ',ih1
        endif
c... store informations in correct cells for this cow
          ny(13)=ih1
c... Write out to new file
        write(20,239)ny
      goto 123
  199 print *,'Number of herds: ',ih1
```  
Since this structure took a lot of effort to figure out it makes sense to document it. It is used quite a lot in the code. This is an implied loop. 
The function reads sequentially one line at a time. It checks if the number of the herd is larger then the number of the last herd. If it is larger, then it updates the ticker (ih1) by +1 and puts that into the new running ID for herds. The function then jumps back to segment 123 (the read function) and repeats for the next line of the input. When the read function reaches the end of file marker in the input it jumps to segment 199 and thereby out of the loop. 

## Structure of Wxx2
`  239 format(i6,3(i4,i7,i4),i1,i6,i4,12i2,9i5,6i4)` This is the structure of Rmain. it has 40 columns. It seems to be that the last six columns from Wxx0 are dropped. These are the month and year of calving of lactations 1:3. It would make sense as the codes have been registered and these values are not needed downstream. 