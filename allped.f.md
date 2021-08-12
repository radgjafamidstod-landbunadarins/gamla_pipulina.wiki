## Description  
This program traces the pedigree.  It checks if all animals in the pedigree are in the observation file from Huppa. If they are not, it adds a line to the observation file with zeroes (since they have no observations) in order for the program that calculates EBV does this for ancestors of animals.  

**I think the program in its entirety can be safely thrown out in the new pipeline** - since DMU trace will do all of this (prune the pedigree to informative individuals) and DMU gives solutions for animals without records (I think). The point of this program is to explode the observation file with animals from the pedigree - so it gets solutions for ancestors.   

**It also drops the first column of Wxx1 (which had the i from preppaped)**

## Conformation traits allped.f  

This program does the same things as above, what is important is the structure of the file, which is as follows: 

1.  idom(1)  = i4 = Birthyear
2.  idom(2)  = i7 = HuppaIDnr
3.  idom(3)  = i4 = RunningID (from huppa)
4. isire(1) = i4 =sire birth year
5. isire(2) = i7 =sire HuppaID
6. isire(3) = i4 =sire Running ID from huppa
7. idam(1) = i4 =dam birth year
8. idam(2) = i7 =dam Huppa ID
9. idam(3) = i4 =dam running ID (from Huppa)
10. isex =i2=Sex of animal
11.  ih2  = i4 = New running ID made in this program  
12.  idom(4)  = i3 = year of scoring -1900, i.e. 2010 will be 110
13.  idom(37)  = i1 = Lactation (1 or 2)
14.  idom(38)  = i2 = Age at first calving (pulled from Rmain from the product pathway)
15.  dom(17) = i2 = 'Boldypt N'
16.  dom(18) = i2 = 'Utlogur N'
17.  dom(19) = i2 = 'Yfirlina N'
18.  dom(20) = i2 = 'Malabreidd N'
19.  dom(21) = i2 = 'Malahalli N'
20.  dom(22) = i2 = 'Malabratti N'
21.  dom(23) = i2 = 'Stada h.hlid N'
22.  dom(24) = i2 = 'Stada h.aftan N'
23.  dom(25) = i2 = 'Klaufahalli N'
24.  dom(26) = i2 = 'Jugurfesta N'
25.  dom(27) = i2 = 'Jugurband N'
26.  dom(28) = i2 = 'Jugurdypt N'
27.  dom(29) = i2 = 'Spenalengd N'
28.  dom(30) = i2 = 'Spenapykkt N'
29.  dom(31) = i2 = 'Spenastada N'
30.  dom(32) = i2 = 'Mjaltir N'
31.  dom(33) = i2 = 'Skap N'

