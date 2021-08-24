Welcome to the gamla_pipulina wiki!

Here is documentation for the old functions that are used in the calculation of EBVs for icelandic dairy cattle.

A graphical representation of the program and its output is found [here](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1&title=gamla%20pipul%C3%B6gn.drawio#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fradgjafamidstod-landbunadarins%2Fgamla_pipulina%2Fmain%2Fgamla%2520pipul%25C3%25B6gn.drawio). **Also contains descriptions of output**.

Some notes on fortran code are found [here](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/Fortran-memo)

## Overall notes on code
The code is quite outdated, as the code is not really written like a program, but a series of scripts that have to be manually edited quite substantially - then compiled and run. It also is built in such a way that it is necessary to run all the traits as the program uses files built in the calculation of production traits for fertility and also to get environmental codes for other traits. This means that efficiency gains are not realized by porting production traits to DMU as the whole of the old pipeline needs still to be maintained and run. The code will not compile on modern hardware as it has custom c functions to send commands to linux console to sort matrices.  

## Milk yield

Order in which the old program was run for old milk yield calculation. Now a test day model is used - however the old code is still necessary for other traits.
1. [preppaprod.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/preppaprod.f)  
2. [codeherd.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/codeherd.f)  
3. [allped.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/allped.f)  
4. [codeid.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/codeid.f)
5. [getif](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/getif.f)
6. [hysplit.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/hysplit.f)
7. [gengr.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/gengr.f)
8. [vegnagg_40](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/vegnagg)   
9. Inbr.f  
10. Preimpl.f  
11. Impl.f  
12. Acc1.f  
13. Acc2.f  
14. Rescale.f  
15. Kynbkyr.f  


## Conformation traits, run order
EBVs are calculated for both the old scoring and new scoring. The new scoring is in utli2/n17 while the old is in utli2/g8

1.	[Prepconf.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/prepconf.f)
2.	[CodeherdNYR.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/codeherdNYR.f)
3.	[Allped.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/allped.f#conformation-traits-allpedf)  
4.	[CodeidNYR.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/codeid.f#codeidnyr-for-conformation-traits)
5.	[GetidNYR.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/getid.f)
6.	[HysplitNYR.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/hysplitNYR.f)
7.	Inbr.f
8.	Preimpl.f
9.	Impl.f
10.	Acc1.f
11.	Acc2.f
12.	Rescale.f
13.	Kynbkyr.f


## Overview of current software and notes on the new software

* The calculation of EBV of all but 6 traits is done via old software written by Ágúst Sigurðsson. The old software is designed in such a way that it requires the data preparation for yield to be run even though the yield traits are now calculated in DMU with data preperation specially designed by JHE.    
* This is because the data preparation for yield also does the coding of environmental variables common to all traits. Care should be taken in the new software to build it in a way that is [modular](https://en.wikipedia.org/wiki/Modular_programming). This fascilitiates it being worked on by multiple programmers since no one programmer writes the entirety of the program. 
* The main drawback of the old software is that it needs a lot of manual editing of files to change input parameters etc and needs specific folder structures. This should all be automated as far as possible to reduce manual editing to a minimum.  
* * Another drawback is that the program uses files from other parts of the program to get certain information. The new program should be designed in such a way that this is not needed. For example are environmental codes gotten from the Rmain file, which is built in the yield pipeline (now defunct because of milk day model. A modular approach is more appropriate, where all information to build the data for DMU is put into each program without the need to resort to this method of picking pieces from here and there. A general subroutine for generating environmental codes can be built and called where needed. 
* There is also a need to incorporate unit testing into the software, for example by having a static dataset with solutions for GEBV that can be used to check if the program works after changes have been made. This should be built into the new program from day 1 - using test driven design methodology.  
* Large parts of Ágústs code can be recycled to use again. It should however be rewritten from top to bottom. Both in order to clarify it with comments but also to modernize the code. Many loops can utilize paralell programming and thus achieve very substantial speed gains. The faster the code runs, the easier it will be to run the calculation of GEBVs program, as it won't take days. 
* The rewriting of old code should be done to make it into `subroutines`. This is so to be able to call the function from R or Python and thus utilize fortran speed with Python/R user friendlyness.  
* * Care must be taken to ensure portability when compiling the fortran code for use in R. See [here](https://masuday.github.io/fortran_tutorial/r.html). Also note that the proper compiler must be chosen to optimize speed from the standpoint of the hardware that will do the routine evaluation. 

Thought also needs to go into the hardware side. As the number of genotyped animals grows, so does the computational load grow exponentially, as the creation of the GMatrix takes sn^2 operations, where s = number of SNPs and n = number of animals. 
