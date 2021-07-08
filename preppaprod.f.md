[preppaprod.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/blob/main/prepprod.f)

This is a cleaning function. It quality filters **both** calving data and milk yield. I thinks this is the reason for why this is run still even though JHE has made a new program for the yield because quality filtering and coding of environmental effects for at least parts of the fertility data (calving interval) is done in this program.  

It also does some coding of environmental things which might also be a reason why it is needed to run.  

**One should be able to exctract out of this program the quality filters for fertility and then throw away the rest of the program, since JHE program does the quality control for milk yield in the current model**  

The program defines functions at the end which are then called in the main function (a gigantic loop through every line of the observation file from huppa.   

## Notes on this program  - KG
This program has to be updated manually before each run of the EBVs. Control lines have to be modified at the top (to tell the program how many animals are in the observation file from huppa and how many animals are in the pedigree. Yearcodes for date of birth and calvings need to be manually entered. This could and should be simplified. The program can check how many lines there are in the observation file and a automatic function for generating codes should be added in. **Quality control of calving interval (above 295 days) should be in Huppa. Should not be able to enter info on calving that cannot be true**

## Brief description of function, what goes in and what comes out  
Input: 
Takes in the observation file from Huppa and the pedigree file from huppa (probably the pedigree file is not prepared each time but only the additions.   
a. Filters data  
b. Does some coding of environmental effects  
c. Writes the output to disc . **Output is used by subsequent programs and is called Wxx0**. ms1.err is a list of observations with errors
* a: No calving date
* b: yield under 800 kg
* c: calving interval under 305 days
* f: All three lactations are full (?? dont understand)
* g: Cow was culled at the end of last lactation (so should be dead but has records after death)
* j: No lactation found in m6join but still nobody read (what is this???)
* e: Record was locked in m6join (do not understand)
* h: same calving date used as in previous lactation
* i: calving date is earlier than last calving date

## Structure of the function
1. Goes through and checks if yield is within reasonable limits and that calving interval is reasonable (above 295 days) and that birthdates are registered. For records that do not fulfill limits the data from that lactation is set to zero.

2. Leibniz test is a counting/error function that makes a vector and counts how many instances are of different types of lactation data in the observation file. Comes after the nonsense filters before so as to remove combinations that are illegal after that filtering step.  
Structure is as follows:  
leibniz(0): 000  
**leibniz(1) : 100**  
leibniz(2): 010  
**leibniz(3): 110**  
leibniz(4): 001  
leibniz(5): 101  
leibniz(6): 011  
**leibniz(7): 111**  

The loop only writes the **bolded** combinations to the output file. I.e. no cows with milk data for 2nd and 3rd lactation but none for 1st lactation.

3. Read pedigree
4. For each observation it checks if the cow is in the pedigree. Should be thrown out since DMU trace does this. 
5. Definies environmental codes. Does this through a loop. For each animal in the file it does the following codes:  
* If the birthyear of the cow is before 1982 it writes a more simplified output. Probably has something to do with the data that was collected before that date.  
*  Makes codes for season of calving, age of animal in months, year and month of calving and calving interval.   

**Definitions of constants in loop:**  
icnt1: counter for observations that have zero yield for 1st lactation  
icnt11: counter for observations that have legal observations for 1st lactation  
icnt2: counter for observations that have zero yield for 2nd lactation  
icnt21: counter for observations that have legal observations for 2nd lactation  
icnt3: counter for observations that have zero yield for 3rd lactation  
icnt31: counter for observations that have legal observations for 3rdlactation  
inn = number of animals with records found in pedigree  
innei = number of animals with records not found in pedigree
cpix = new ID made by combining birthyear, birthfarm and individual ID ??
aett = matrix for the pedigree file  

## description of the input file for milk yield- **information from JHE**
prod(1,i) = birthyear of animal i  
prod(2,i)  = ID of birthfarm of animal i  
prod(3,i)  = individual id of animal i  
prod(4,i) = reason for culling code  
prod(5,i) = year of 1st calving  
prod(6,i) = month of 1st calving  
prod(7,i) = year of 2nd calving  
prod(8,i) = month of 2nd calving  
prod(9,i) = year of 3rd calving  
prod(10, i ) = month of 3rd calving  
prod(11,i) = calving interval between 1st and 2nd lactation??  
prod(12,i) = calving interval between 2nd and 3rd??  
prod(13,i) = calving interval between 3rd and 4th?   
prod(14,i) = milk yield 1st lactation  
prod(15,i) = milk yield 2nd lactation  
prod(16,i) = milk yield 3rd lactation  
prod(17,i)= fat yield 1st,  
prod(18,i)= fita2,  
prod(19,i)= fita3,  
prod(20,i)= protein1,  
prod(21,i)= protein2,  
prod(22,i)= protein3,  
prod(23,i)= fp1,  
prod(24,i)= fp2,  
prod(25,i)= fp3,  
prod(26,i)= pp1,  
prod(27,i)= pp2,  
prod(28,i)= pp3,  
prod(29,i)= farm number - busnr(skyrslu),  
prod(30,i)= id (gripanr),   
prod(31,i)= unknown,   

## Environmental codes for fixed effects  
The program defines a number of functions at the end of the document. They are to code for certain environmental effects. These are general things which are needed for most traits I presume so they should not be inside a program specifically for milk yield. Also JHE has made another program that does the quality control for milk yield.

`codeyear`  *Year and month of calving*
Takes in two arguments, iar and iman. These are year and month of calving. Makes a new variable ima from iar*100+iman. This makes a longdate of the type yyyyddm and then assigns codeyears based on this variable. This is updated manually for each run of the program. It puts the yearcode 0 for all animals born before 1979.

`codeseas`  *Season of calving*
This takes in one argument, iman (the month of calving). It adds 6 to iman if month of calving is below 7 (July) or subtracts 6 if birthmonth is above 7. So a 7-13 in season code means calving in the first half of the year while 1-6 means a calving in the second half of the year. 

`codeage`   - *Age of animal in months*
takes in 5 arguments this fu, ifar = birthyear of animal i, ifman = iaett(10), this is the month of birth for animal i (it is extremely convoluted how this argument is passed)., ibar = year of calving, ibman = month of calving , iparity = 1,2,3 (called for each parity). iaett(10) is set in the trace program. If the `binsok` program returns true (that is the trace program) iaett(10) is set to aett(13,pl). pl is the line number of the pedigree file. 
* Note: at some point the month of birth for animal i (ifman) was pulled from the old pedigree file. That part is commented out of the program now. Why this was done I have no idea. As far as I can understand the current code, the year of birth of animal i is gotten from the pedigree file from huppa.is. *This is done because the observation file does not have month of birth*. This is suboptimal as the observation file from Huppa **should** have all the information to build the environmental codes for the model  

`codeci`  - *Calving interval*
Takes in two arguments, ici = calving interval and idisp = reason for culling code. This makes 10 day bins for calving interval uptil 500 days, after that it puts in 3 bins, for 501-550 and 551 - 990 days. Also puts in a special code (codeci 23) for culling reasons 1,2 or 6. 

## Description of output Wxx0  
Description of each column in Wxx0. TO BE FINISHED
`c... Write out to new file
        write(20,239)i,(iaett(j),j=1,9),2,
     + prod(29,i),0,(ifix(jj),jj=1,12),(prod(jjj,i),jjj=14,28),
     + (prod(jjj,i),jjj=5,10)
`
Format statement is: `  239 format(i6,3(i4,i7,i4),i1,i6,i4,12i2,9i5,6i4,3(i4,i2))` and has 46 columns. This is strange since the output of downstream Wxx2 has 40 columns  
**Wxx0. Description of the file written to Wxx0.**   This is the best guess as is. Nontrivial to reverse engineer the loops especially when the programs takes information from pedigree output to put into the observation file.  
index.numb. -  description  
1	i = index numer á loop  - this is replaced downstream with a running ID for animals **I cannot find that step however**  
2	iaett(1) = prod(1,i) = birthyear of animal i  
3	iaett(2) = prod(2,i) = ID of birthfarm of animal i  
4	iaett(3) = prod(3,i) = individual id of animal i  
5	iaett(4) = aett(4,pl) = vixl(4) = aett(7,i) = i4 = month of birth of animal i  
6	iaett(5) = aett(5) = vixl(5) = aett(8) = ??  
7	iaett(6) = aett(6) = vixl(6) = aett(9) = ??  
8	iaett(7) = aett(7) = vixl(1) = aett(4) = ??  
9	iaett(8) = aett(8) = vixl(2) = aett(5) = ??  
10	iaett(9) = aett(9) = vixl(3) = aett(6) = ??  
11	2 **Probably sex of animal**    
12	prod(29,i) = farm number - busnr(skyrslu),  
13	0 ** this is a placeholder for the new farm ID made in codeherd.f**    
14	ifix(1) = codeyear, 1st par  
15	ifix(2) = codeyear, 2nd par  
16	ifix(3) = codeyear, 3rd par  
17	ifix(4) = codeseas, 1st par  
18	ifix(5) = codeseas, 2nd par  
19	ifix(6) = codeseas, 3rd par  
20	ifix(7) = codeage, 1st par  
21	ifix(8) = codeage, 2nd par  
22	ifix(9) = codeage, 3rd par  
23	ifix(10) = codeci, 1st par  
24	ifix(11) = codeci, 2nd par  
25	ifix(12) = codeci, 3rd par  
26	prod(14,i) = milk yield 1st lactation  
27	prod(15,i) = milk yield 2nd lactation  
28	prod(16,i) = milk yield 3rd lactation  
29	prod(17,i)= fat yield 1st,  
30	prod(18,i)= fita2,  
31	prod(19,i)= fita3,  
32	prod(20,i)= protein1,  
33	prod(21,i)= protein2,  
34	prod(22,i)= protein3,  
35	prod(23,i)= fp1,  
36	prod(24,i)= fp2,  
37	prod(25,i)= fp3,  
38	prod(26,i)= pp1,  
39	prod(27,i)= pp2,  
40	prod(28,i)= pp3,  
41	prod(5,i) = year of 1st calving  
42	prod(6,i) = month of 1st calving  
43	prod(7,i) = year of 2nd calving  
44	prod(8,i) = month of 2nd calving  
45	prod(9,i) = year of 3rd calving  
46	prod(10, i ) = month of 3rd calving  

