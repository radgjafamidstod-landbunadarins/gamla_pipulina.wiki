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

## Detailed description

Note on formatting of read: 
`    1 read(09,'(52x,i6,i4,12i2)',end=2)hj,fix(1),(fix(k),k=4,15)` 
It puts in the data from Rmain into 4 holders. hj, which is defined as an integer, and then the first element of fix as well as elements 4:15 (n=12). The format statement `'(52x,i6,i4,12i2)'` means to skip the first 52 columns, then an integer of length 6 (unknown at this point) integer of length 4 (farm ID, which was changed in codeherd.f) and then 12 integers of length 2 (environmental codes). This saves a lot of memory since not everything from Rmain is needed in this program. 

What I do not understand is that Rmain has all the animals, while the read line seems to indicate that it is the data for 1 animal that is being read. 
**Possible explanation**: Maybe the control flow works like this:  
Read one line into the corresponding vectors, fill upp dist for that farm and age class, then go back to reading step. Repeat until the end of input is reached, at which point the program breaks from this part into the "continue" statement.  

Dist is a counting matrix. It has dimensions of `number_herds x number_years`. It is filled up in line 88:90,  
 `if(fix(4).gt.0)then` if ID of herd is larger than zero  
`          dist(fix(1),fix(4))=dist(fix(1),fix(4))+1` then age class is +1 in dist
 `hjord(fix(1))=hj`  
