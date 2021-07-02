This is a cleaning function. It quality filters both calving data and milk yield. I thinks this is the reason for why this is run still even though JHE has made a new program for the yield because quality filtering of the fertility data (calving interval) is done in this program.  

It also does some coding of environmental things which might also be a reason why it is needed to run.  

**One should be able to exctract out of this program the quality filters for fertility and then throw away the rest of the program, since JHE program does the quality control for milk yield in the current model**  

This program also *declares* function that do environmental coding although it *doesnt use them* in the program (see lines 495 - 781). Not sure as to why.   

Input: 
Takes in the observation file from Huppa (this is actually assumed based on flæðiskema rather than known). 
a. Filters data
b. Does some coding of environmental effects
c. Writes the output to disc

Program writes 3 files. 

ms1.err is a list of observations with errors
* a: No calving date
* b: yield under 800 kg
* c: calving interval under 305 days
* f: All three lactations are full (?? dont understand)
* g: Cow was culled at the end of last lactation (so should be dead but has records after death)
* j: No lactation found in m6join but still nobody read (what the hell is this???)
* e: Record was locked in m6join (do not understand)
* h: same calving date used as in previous lactation
* i: calving date is earlier than last calving date

Declares some matrices for further use
`integer prod(31,noani),pl,aett(13,noed),ifix(12),iaett(10)`
* prod, 31x number of animals (noani)
* pl (no clue)
* aett, 13 x noed (dont know what noed is)
* ifix vector of length 12
* iaett vector of length 10

## Structure of the function
1. Goes through and checks if yield is within reasonable limits and that calving interval is reasonable (above 295 days) and that birthdates are registered. 

2. Leibniz test is a counting/error function that makes a vector and counts how many instances are of different types of lactation data in the observation file. Structure is as follows:  
leibniz(0): 000  
**leibniz(1) : 100**  
leibniz(2): 010  
**leibniz(3): 110**  
leibniz(4): 001  
leibniz(5): 101  
leibniz(6): 011  
**leibniz(7): 111**  

The loop only writes the **bolded** combinations to the output file.

3. Read pedigree
4. For each observation it checks if the cow is in the pedigree. Should be thrown out since DMU trace does this. 
5. Definies environmental codes. Does this through a loop. For each animal in the file it does the following codes:  
* If the birthyear of the cow is before 1982 it writes a more simplified output. Probably has something to do with the data that was collected before that date.  
* **impossible to figure out environmental codes without knowing the structure of the prod file. Need to get that from Stefna **
**Definitions of constants in loop:  **
icnt1: counter for observations that have zero yield for 1st lactation  
icnt11: counter for observations that have legal observations for 1st lactation  
icnt2: counter for observations that have zero yield for 2nd lactation  
icnt21: counter for observations that have legal observations for 2nd lactation  
icnt3: counter for observations that have zero yield for 3rd lactation  
icnt31: counter for observations that have legal observations for 3rdlactation  
inn = fjöldi gripa sem fundust í ættartré  
innei = fjöldi gripa sem fundust ekki í ættartré  
cpix = new ID made by combining birthyear, birthfarm and individual ID ??
aett = matrix for the pedigree file  

## description of the input file - **this is a major pain in the ass to have to reverse engineer**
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


