## Description 
[hysplit.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/blob/main/hysplit.f)  
This programs makes fixed effects for seaon - herd - year. Does some checking of bin sizes. Program requires a bunch of parameters in the control section. This is a very important piece of the program. It should be thoroughly analyzed and properly documented and then implemented into the new pipeline. It is conceivable that JHE already has done this in his work on TDM model. 

## Notes on program - KG 
Performance wise I do not think this part requires very optimized code, since although it does a large nested loop (n.farms x n.years) ~ 50k cycles, the computations are not memory heavy, nothing needs to be written to disc except at the end. The pertinant bits in this program is the bit which checks bin sizes for herd-year classes and updates. The focus of this article is on the working of that code. 

## Input and output
Needs to know the number of animals in the pedigree, number of traits (in this case 3, since this is milk). Number of herds (which is calculated in  [codeherd.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/codeherd.f) and number of year classes. This has to be updated each time the program is run. It has a parameter that defines the minimum amount of herdmates that are considered legal (x=3).

Input: Rmain  
Output:  
* Rhydis.1st  
* Rhydis.2nd  
* Rhydis.3rd  
* Fixed.txt (this is the important bit, it is the fixed effects in the model)
* * It is a large vector (nrow = n.animal) with all the codes for environment and assigns each animal into herd-year groups. 

## Detailed description

Note on formatting of read: 
`    1 read(09,'(52x,i6,i4,12i2)',end=2)hj,fix(1),(fix(k),k=4,15)` 
It puts in the data from Rmain into 4 holders. hj, which is defined as an integer, and then the first element of fix as well as elements 4:15 (n=12).  
The format statement `'(52x,i6,i4,12i2)'` means to skip the first 52 columns, then:  
* integer of length 6 (old farm number/skýrsluhaldsbú) - hj  
* integer of length 4 (farm ID, which was changed in codeherd.f) fix(1)  
* 12 integers of length 2 (environmental codes) fix(4:12)  
```fortran
c...2000 vandi
  239 format(i6,3(i4,i7,i4),i1,i6,i4,12i2,9i5,6i4)
    1 read(09,'(52x,i6,i4,12i2)',end=2)hj,fix(1),(fix(k),k=4,15)
        fix(2)=fix(1)
        fix(3)=fix(1)
        if(fix(4).gt.0)then
          dist(fix(1),fix(4))=dist(fix(1),fix(4))+1
          hjord(fix(1))=hj
        endif
      goto 1
    2 continue
      do i=1,noherds
        write(25,'(15i3)')(dist(i,j),j=1,noyears)
```  
1. Reads 1 line of input. Skips first 52 columns of input, then expects integers of length `i6,i4,12i2`. Puts these into hj, fix(1) and fix(4:15).  
2. Puts fix(2) and fix(3) as fix(1) - fix(1) is the sequential number of farm  
3. If fix(4) (age code) is not 0 then +1 is added to the proper place in dist, line of the corresponding farm and column of the corresponding year class.  
4. goto 1 points the program back to the read function to repeat. I think this is called an implied do loop.  
Note: goto should be avoided at all costs in code, since it makes the program very difficult to follow! [This](https://stackoverflow.com/questions/12567087/implied-do-vs-explicit-loop-with-io) stackexchange does indicate that implied do loops are very efficient so that might explain why it was coded in this way. In modern fortran one should use `read(*, iostat = iostat)` and use case_when iostat > 0 instead of this end thing. 


Dist is a counting matrix. It has dimensions of `number_herds x number_years`. Its elements is a counting of age classes within each farm. So a sum of all rows == sum of animals in the observation file. 

The next few bits do some operations on dist. It is by way of a large loop, through all the farms. It does two things, it counts possible herd-year classes for each herd and how many have more than x (3) members. It keeps a record on how many HY classes are above 0 (ic1), how many above 0 but below x (3) (ic2) and then if there are illegal (<x) classes it does some further operations explained below. 

```fortran
c...count possible HY classes for this herd
c......count HY classes larger than 2 for this herd
        do j=1,noyears
          ict=ict+dist(i,j)
          if(dist(i,j).gt.0)then
            ic1=ic1+1
            itclass(ic1)=j
            index(j)=ic1
          endif
          if(dist(i,j).gt.0.and.dist(i,j).lt.x)ic2=ic2+1
          tclass(j)=dist(i,j)
        enddo
```
If herd-year classes are illegal, i.e. it contains fewer than x=3 members it does a series of checks. If the herd-year class is of a too low size, it combines it with the year above (so older lactations). It then checks to see if that was enough and does this once. This is enough since x = 3. **However this means that this code could not handle an arbitrary number for x - since the checks would need to be redesigned**.  

It uses the vector `index `to keep track of which year codes are supposed to be assigned to each year group. Index is a vector of length equal to the number of years. For example, suppose an animal from farm i is in codeyear 3 which was too small and was combined with codeyear 2. This would mean that in dist ( i, 3) = 2 which is then combined with the farm ID to make a HY variable in the aptly named matrix hy. 

The way the program combines classes is via this loop. Remember that the loop is through each farm, through each year. It checks if the number of animals in current year is less than x=3. If it is, it adds the number of animals in this class to the number of animals in last year and sets the HY group for current year as the HY group from last year. 

```fortran
c...check if last HY class has enough members
            oic1=ic1
            if(tclass(itclass(ic1)).lt.x)then 
              tclass(itclass(ic1-1))=tclass(itclass(ic1-1))+ 
     +        tclass(itclass(ic1))
              tclass(itclass(ic1))=0 
              index(itclass(ic1))=ic1-1 
              ic1=ic1-1 
            endif

```

### Building hy matrix
For the solving of equations the program writes out a matrix called hy [n.obs x n.fixed.effects). This will not be built the same way in the future since DMU wants a single file with observations (real) and codes for fixed effects (integers). So that part of the program will be defunct. 


### Output
* Fixed effects, n.obs x n.fixed effects. Note that the rows are arranged so row = 1 is animal with running ID = 1. Columns are:
1. farm.numb.orginal 
2. hy.code.lact1
3. hy.code.lact2
4. hy.code.lact3
5. 14 ifix(1) = codeyear, 1st par  
6. codeyear, 2ndpar  
7. codeyear, 3rdpar  
8. codeseas, 1stpar  
9. codeseas, 2ndpar  
10. codeseas, 3rdpar  
11. codeage, 1stpar  
12. codeage, 2ndpar  
13. codeage, 3rdpar  
14. codeci, 1stpar  
15. codeci, 2ndpar  
16. codeci, 3rdpar  
17. milk yield1stpar  
18. milk yield2ndpar  
19. milk yield3rdpar  
20. fat yield1stpar  
21. fita2, yield2ndpar  
22. fita3, yield3rdpar  
23. protein1, yield1stpar  
24. protein2, yield2ndpar  
25. protein3, yield3rdpar  
26. fp1, 
27. fp2, 
28. fp3, 
29. pp1, 
30. pp2, 
31. pp3, 

Other files written out (probably not needed since DMU has 1).  
* trait1.txt has the observations for all animals for milk yield 3 columns, 1st,2nd,3rd lactation  
* trait2.txt has the observations for all animals for fat yield 3 columns, 1st,2nd,3rd lactation  
* trait3.txt has the observations for all animals for protein yield 3 columns, 1st,2nd,3rd lactation  
* trait4.txt has the observations for all animals for fat % 3 columns, 1st,2nd,3rd lactation  
* trait5.txt has the observations for all animals for protein %. 3 columns, 1st,2nd,3rd lactation  
* birthy.txt has the orginal farm id for all animals
* sex.txt has the sex of all animals
