This program makes codes for herd numbers. It works similar to "codeherd.f" in the production traits. As it uses a compiled c function that is called via "call" to spawn child processes in the linux terminal. This is the reason for the fact that very old compilers have to be used as the c code won't compile on modern compilers. 

## What it does  
The function reads sequentially one line at a time. It checks if the number of the herd is larger then the number of the last herd. If it is larger, then it updates the ticker (ih1) by +1 and puts that into the new running ID for herds. The function then jumps back to segment 123 (the read function) and repeats for the next line of the input. When the read function reaches the end of file marker in the input it jumps to segment 199 and thereby out of the loop. 
  
```fortran    
123 read(10,210,end=199)ny
        if(ny(2).gt.lasth)then
          ih1=ih1+1
          lasth=ny(2)
          print *,'New herd: ',ih1
        endif
c... store informations in correct cells for this cow
c... Write out to new file
        write(20,220)(ny(k),k=1,3),ih1,(ny(l),l=4,23)
      goto 123
  199 print *,'Number of herds: ',ih1
```  

## Structure of output (called conf.Wxx1)  

1. idom(1) = i4 = Birthyear
2. idom(2) = i7 = HuppaIDnr
3. idom(3) = i4 = RunningID (from huppa)
4. ih2 = i4 = Running herd ID made in codeherdNYR  
5. idom(4) = i3 = year of scoring -1900, i.e. 2010 will be 110
6. idom(37) = i1 = Lactation (1 or 2)
7. idom(38) = i2 = Age at first calving (pulled from Rmain from the product pathway)
8. dom(17)= i2 = 'Boldypt N'
9. dom(18)= i2 = 'Utlogur N'
10. dom(19)= i2 = 'Yfirlina N'
11. dom(20)= i2 = 'Malabreidd N'
12. dom(21)= i2 = 'Malahalli N'
13. dom(22)= i2 = 'Malabratti N'
14. dom(23)= i2 = 'Stada h.hlid N'
15. dom(24)= i2 = 'Stada h.aftan N'
16. dom(25)= i2 = 'Klaufahalli N'
17. dom(26)= i2 = 'Jugurfesta N'
18. dom(27)= i2 = 'Jugurband N'
19. dom(28)= i2 = 'Jugurdypt N'
20. dom(29)= i2 = 'Spenalengd N'
21. dom(30)= i2 = 'Spenapykkt N'
22. dom(31)= i2 = 'Spenastada N'
23. dom(32)= i2 = 'Mjaltir N'
24. dom(33)= i2 = 'Skap N'


