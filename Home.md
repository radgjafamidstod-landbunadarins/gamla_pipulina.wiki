Welcome to the gamla_pipulina wiki!

Here is documentation for the old functions that are used in the calculation of EBVs for icelandic dairy cattle.

A graphical representation of the program and its output is found [here](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1&title=gamla%20pipul%C3%B6gn.drawio#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fradgjafamidstod-landbunadarins%2Fgamla_pipulina%2Fmain%2Fgamla%2520pipul%25C3%25B6gn.drawio). **Also contains descriptions of output**.

Some notes on fortran code are found [here](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/Fortran-memo)

Order in which the old program was run for old milk yield calculation. Now a test day model is used - however the old code is still necessary for other traits. 
1. [preppaprod.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/preppaprod.f)  
2. [codeherd.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/codeherd.f)  
3. [allped.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/allped.f)  
4. [codeid.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/codeid.f)
5. [getif](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/getif.f)
6. [hysplit.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/hysplit.f)
7. [gengr.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/gengr.f)


## Overview of current software and notes on the new software
The calculation of EBV of all but 6 traits is done via old software written by Ágúst Sigurðsson. The old software is designed in such a way that it requires the data preparation for yield to be run even though the yield traits are now calculated in DMU with data preperation specially designed by JHE. This is because the data preparation for yield also does the coding of environmental variables common to all traits. Care should be taken in the new software to build it in a way that is [modular](https://en.wikipedia.org/wiki/Modular_programming). This fascilitiates it being worked on by multiple programmers since no one programmer writes the entirety of the program. 

The main drawback of the old software is that it needs a lot of manual editing of files to change input parameters etc and needs specific folder structures. This should all be automated as far as possible to reduce manual editing to a minimum. There is also a need to incorporate unit testing into the software, for example by having a static dataset with solutions for GEBV that can be used to check if the program works after changes have been made. 

Thought also needs to go into the hardware side. As the number of genotyped animals grows, so does the computational load grow exponentially, as the creation of the GMatrix takes sn^2 operations, where s = number of SNPs and n = number of animals. 
