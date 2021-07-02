This is a cleaning function. It quality filters both calving data and milk yield. I thinks this is the reason for why this is run still even though JHE has made a new program for the yield because quality filtering of the fertility data (calving interval) is done in this program. 

**One should be able to exctract out of this program the quality filters for fertility and then throw away the rest of the program, since JHE program does the quality control for milk yield in the current model**

Input: 
Takes in the observation file from Huppa. 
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

The program is a loop that loops through 1:number of animals. It does a series of error checks. 
* Leibniz test, this is a test to see if the animal has observations for protein, fat and milk yield in each lactation and checks if it is "legal", so any of 000, 100, 110, 111.  

**Definitions of constants in loop:  **
icnt1: counter for observations that have zero yield for 1st lactation  
icnt11: counter for observations that have legal observations for 1st lactation  
icnt2: counter for observations that have zero yield for 2nd lactation  
icnt21: counter for observations that have legal observations for 2nd lactation  
icnt3: counter for observations that have zero yield for 3rd lactation  
icnt31: counter for observations that have legal observations for 3rdlactation  
inn = fjöldi gripa sem fundust í ættartré  
innei = fjöldi gripa sem fundust ekki í ættartré  


prod(4,i) = birthdate 1 ?  
prod(5,i) = birthdate 2 ?   
prod(7,i) = ?  
prod(11,i) = calving interval between 1st and 2nd lactation??  
prod(12,i) = calving interval between 2nd and 3rd??  
prod(13,i) = calving interval between 3rd and 4th?   
prod(14,i) = milk yield 1st lactation  
prod(15,i) = milk yield 2nd lactation  
prod (16,i) = milk yield 3rd lactation  