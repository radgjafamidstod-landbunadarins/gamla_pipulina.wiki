# Description 
[hysplit.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/blob/main/hysplit.f)  
This programs makes fixed effects for seaon - herd - year. Does some checking of bin sizes. Program requires a bunch of parameters in the control section. This is a very important piece of the program. It should be thoroughly analyzed and properly documented and then implemented into the new pipeline. It is conceivable that JHE already has done this in his work on TDM model. 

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
Note: goto should be avoided at all costs in code, since it makes the program very difficult to follow! [This](https://stackoverflow.com/questions/12567087/implied-do-vs-explicit-loop-with-io) stackexchange does indicate that implied do loops are very efficient so that might explain why it is coded in this way. 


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

TODO: 
1. Review how it updates bin sizes in HY classes
2. Review how it builds hy matrix
3. Check what Rhydis.1st/2nd/3rd contain - I believe it is the observations.