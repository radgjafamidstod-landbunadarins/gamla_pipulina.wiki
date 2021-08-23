This programs gathers and prepares EBVs for export into huppa. 
Input: 
```fortran
      open(11,file=pth1//'mjolk/vinnsla/Rmain')
      open(14,file=pth1//'utli2/g8/conf.Rmain')
      open(15,file=pth1//'utli2/n17/conf.Rmain')
      open(16,file=pth1//'mjaltir/vinnsla/mjalt.Rmain')
      open(17,file=pth1//'index/lausnir/jan2021/nautskrEs.j21') !ending BHB
      open(21,file=pth1//'tdm/afurdir/tdmebv.txt')
      open(22,file=pth1//'mjolk/frjos/vinnsla/rescaleB.sol')
      open(23,file=pth1//'tdm/afurdir/scsebv.txt')
      open(24,file=pth1//'utli2/g8/rescaled.so_base2008') !skolun fra 2008!
      open(25,file=pth1//'utli2/n17/rescaled.sol')
      open(26,file=pth1//'mjaltir/rescaled.sol')
	  open(27,file=pth1//'tdm/afurdir/perebv.txt')
      open(31,file=pth1//'tdm/afurdir/accuracy.sol')
      open(33,file=pth1//'tdm/afurdir/accuracy_f.sol')
      open(34,file=pth1//'utli2/g8/impl/acc/accuracy.sol')
      open(35,file=pth1//'utli2/n17/impl/acc/accuracy.sol')
      open(36,file=pth1//'mjaltir/acc/accuracy.sol')
```

Output: 
```fortran
      open(44,file=pth1//'index/lausnir/bassi.jan21NMb',status='new') !Jan2021
```

It does calculations to take index weights into account.  
Milk yield: 1st lactation * 0,5 + 2nd lactation * 0,3 + 3rd lactation * 0,2  
Fat kg:     1st lactation * 0,5 + 2nd lactation * 0,3 + 3rd lactation * 0,2  
Protein kg: 1st lactation * 0,5 + 2nd lactation * 0,3 + 3rd lactation * 0,2  
Fat%:       1st lactation * 0,5 + 2nd lactation * 0,3 + 3rd lactation * 0,2  
Protein% :  1st lactation * 0,5 + 2nd lactation * 0,3 + 3rd lactation * 0,2  
Body (skrokkur): Bolur*0,3 + Malir *0,3 + Fotstada (G) *0,3 + Yfirlina * 0,1
Udder: jugurfesta * 0,35 + jugurband *0,15 + jugurdypt * 0,50  
Teats: Spenalengd (styttri) 0,30 + Spenaþykkt (thynnri, einkunn snuid) * 0,30 + Spenastadsetning* 0,40  
Milking: Milking (old) *0,3 + Milking new * 0,3 + Milk order (mjaltarod) * 0,4  
Temperament: Temperament old * 0,5 + temperament new * 0,5  

Overall selection index for bulls:
Yield 36%  
Fertility 10%  
SCC 8% 
Udder 10%  
Teats 10%  
Milking 8%  
Temperament 8%  
Longevity 10%  

Overall selection index for cows:
Yield 36%  
Fertility 11%  
SCC 9% 
Udder 11%  
Teats 13%  
Milking 10%  
Temperament 10%  
Longevity 0%  


Output is as follows
Column 1 = Huppa ID  
Column 2 = Yield  
Column 3 = Yield  
Column 4 = Yield  
Column 5 = Yield  
Column 6 = Yield  
Column 7 = Yield  
Column 8 = Yield  
Column 9 = Yield  
Column 10 = Yield  
Column 11 = Yield  
Column 12 = Yield  
Column 13 = Yield  
Column 14 = Yield  
Column 15 = Yield  
Column 16 = Yield  
Column 17 = Fertility  
Column 18 = Fertility  
Column 19 = Fertility  
Column 20 = SCC  
Column 21 = SCC  
Column 22 = SCC  
Column 23 = Conformation traits (old)  
Column 24 = Conformation traits (old)  
Column 25 = Conformation traits (old)  
Column 26 = Conformation traits (old)  
Column 27 = Conformation traits (old)  
Column 28 = Conformation traits (old)  
Column 29 = Conformation traits (old)  
Column 30 = Conformation traits (old)  
Column 31 = Conformation traits (old)  
Column 32 = Conformation traits (old)  
Column 33 = Conformation traits (old)  
Column 34 = Conformation traits (new)  
Column 35 = Conformation traits (new)  
Column 36 = Conformation traits (new)  
Column 37 = Conformation traits (new)  
Column 38 = Conformation traits (new)  
Column 39 = Conformation traits (new)  
Column 40 = Conformation traits (new)  
Column 41 = Conformation traits (new)  
Column 42 = Conformation traits (new)  
Column 43 = Conformation traits (new)  
Column 44 = Conformation traits (new)  
Column 45 = Conformation traits (new)  
Column 46 = Conformation traits (new)  
Column 47 = Conformation traits (new)  
Column 48 = Conformation traits (new)  
Column 49 = Conformation traits (new)  
Column 50 = Conformation traits (new)  
Column 51 = Rank order milk (Mjaltaröð)  
Column 52 = Rank order quality (gæðaröð)  
Column 53 = Longevity (ending)  
Column 54 = Index yield  
Column 55 = Index fertility  
Column 56 = Index SCC  
Column 57 = Index Udder  
Column 58 = Index Teats  
Column 59 = Index Temperament  
Column 60 = Index yield with weight  
Column 61 = Index fertility with weight  
Column 62 = Index SCC with weight  
Column 63 = Index Body (skrokkur)  
Column 64 = Index Udder with weight  
Column 65 = Index Teats with weight  
Column 66 = Index Milking with weight  
Column 67 = Index temperament with weight  
Column 68 = Index longevity with weight  
Column 69 = Accuracy yield  
Column 70 = Accuracy yield  
Column 71 = Accuracy SCC  
Column 72 = Accuracy SCC  
Column 73 = Accuracy Conformation old  
Column 74 = Accuracy Conformation old  
Column 75 = Accuracy Conformation New  
Column 76 = Accuracy Conformation New  
Column 77 = Accuracy mjaltir  
Column 78 = Accuracy mjaltir  
Column 79 = Accuracy Longevity  
Column 80 = Mjólkurúthald  
Column 81 = Mjólkurúthald  
Column 82 = Mjólkurúthald  


