## Description
This program makes a new id and sorts them according to this new ID. The main file (Wxx2 at this point) is sorted on : Year-sex-farmID-individualID  

The program just puts in a new variable, running ID that goes from 1:number of records. 

Input: Wxx2  
Output: Rmain

## Structure of Rmain
Same as Wxx2, with one column with unique running ID added at the front. 

`210 format(i6,a149)` is the formatting statement. Means to write one integer of length 6 and a charachter of length 149 (everything else). 
What is surprising is that the new ID is appended at the front. This is surprising since it doesnt seem that the i from preppaprod.f is ever dropped.