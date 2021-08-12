This program prepares the conformation traits for EBVs. It has a number of data quality steps but not all of them. A bunch of data quality filters are downstream in the program, in the hysplit.f - this should be changed in new software, as it is confusing to mix different operations. 

The program writes out seperate observation files, for the old and new scoring (g8 and n17 respectevely)

Input: 
1. conformation traits from Huppa (called conf.gogn.yymm)  
2. production observation file, products.MMyy  
3. Rmain file from production pathway  


## Data quality filters in the program  
1.	Checks if linear conformation traits are legal (note that Huppa probably has input rules for this). Note that the program does not correct errors, the user must delete records manually if errors are found. New program should do this automatically but with a setting to disable.   
2.	If Size is below 150 (cm) – write to log  
3.	If old scoring is 0, write to log  
4.	If old milking score is below 10 or above 20, write to log  
5.	If temperement is 0 or above 5, write to log  
6.	Checks if all new (linear scores) are between 1-9, if not write to log  
7.	Sets month of scoring to May if it is missing  
8.	Makes the variable ageclass– environmental code for age at first calving  
9.	If ageclass is 0 it is set to ageclass 6 (27 months– average. Possible to update this).  
10.	Makes a variable based on if the cow is scored after first calving or 2nd calving.  
11.	Deletes all records of scoring made before the year 2000  

## Structure of the output  
Note - this is only the "new" scoring, for the structure of the old scores, see the code. It is unnecessary to calculate EBVs for the old scores as they have no weight in the breeding goal.  

```fortran
  222 format(i4,i7,i4,i3,i1,i2,17i2)
          write(22,222)idom(1),idom(2),idom(3),idom(4)-1900,
     +    idom(37),idom(38),(idom(k),k=17,33)
```
idom(1) = i4 = Birthyear  
idom(2) = i7 = HuppaIDnr  
idom(3) = i4 = RunningID (from huppa)  
idom(4) = i3 = year of scoring -1900, i.e. 2010 will be 110   
idom(37) = i1 = Lactation (1 or 2)  
idom(38) = i2 = Age at first calving (pulled from Rmain from the product pathway)  
dom(17)= i2 =  'Boldypt N'  
dom(18)= i2 =  'Utlogur N'  
dom(19)= i2 =  'Yfirlina N'  
dom(20)= i2 =  'Malabreidd N'  
dom(21)= i2 =  'Malahalli N'  
dom(22)= i2 =  'Malabratti N'  
dom(23)= i2 =  'Stada h.hlid N'  
dom(24)= i2 =  'Stada h.aftan N'  
dom(25)= i2 =  'Klaufahalli N'  
dom(26)= i2 =  'Jugurfesta N'  
dom(27)= i2 =  'Jugurband N'  
dom(28)= i2 =  'Jugurdypt N'  
dom(29)= i2 =  'Spenalengd N'  
dom(30)= i2 =  'Spenapykkt N'  
dom(31)= i2 =  'Spenastada N'  
dom(32)= i2 =  'Mjaltir N'  
dom(33)= i2 =  'Skap N'  
 