## Description
This program makes a new id and sorts them according to this new ID. The main file (Wxx2 at this point) is sorted on : Year-sex-farmID-individualID  

The program just puts in a new variable, running ID that goes from 1:number of records. 

Input: Wxx2  
Output: Rmain

## Structure of Rmain
Same as Wxx2, with one column with unique running ID added at the front. 

`210 format(i6,a149)` is the formatting statement. Means to write one integer of length 6 and a charachter of length 149 (everything else). first column was dropped in allped.f

## CodeidNYR for conformation traits  

Works the same as above, the output is the same as allped.f - with a new running ID added at the front
Structure of output, called conf.Rmain is:

1. New running ID  =i6=
2.  idom(1)  = i4 = Birthyear
3.  idom(2)  = i7 = HuppaIDnr
4.  idom(3)  = i4 = RunningID (from huppa)
5. isire(1) = i4 =sire birth year
6. isire(2) = i7 =sire HuppaID
7. isire(3) = i4 =sire Running ID from huppa
8. idam(1) = i4 =dam birth year
9. idam(2) = i7 =dam Huppa ID
10. idam(3) = i4 =dam running ID (from Huppa)
11. isex =i2=Sex of animal
12.  ih2  = i4 = New running ID made in this program  
13.  idom(4)  = i3 = year of scoring -1900, i.e. 2010 will be 110
14.  idom(37)  = i1 = Lactation (1 or 2)
15.  idom(38)  = i2 = Age at first calving (pulled from Rmain from the product pathway)
16.  dom(17) = i2 = 'Boldypt N'
17.  dom(18) = i2 = 'Utlogur N'
18.  dom(19) = i2 = 'Yfirlina N'
19.  dom(20) = i2 = 'Malabreidd N'
20.  dom(21) = i2 = 'Malahalli N'
21.  dom(22) = i2 = 'Malabratti N'
22.  dom(23) = i2 = 'Stada h.hlid N'
23.  dom(24) = i2 = 'Stada h.aftan N'
24.  dom(25) = i2 = 'Klaufahalli N'
25.  dom(26) = i2 = 'Jugurfesta N'
26.  dom(27) = i2 = 'Jugurband N'
27.  dom(28) = i2 = 'Jugurdypt N'
28.  dom(29) = i2 = 'Spenalengd N'
29.  dom(30) = i2 = 'Spenapykkt N'
30.  dom(31) = i2 = 'Spenastada N'
31.  dom(32) = i2 = 'Mjaltir N'
32.  dom(33) = i2 = 'Skap N'



