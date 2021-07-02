This is a cleaning function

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


Output