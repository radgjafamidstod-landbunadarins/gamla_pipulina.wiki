Welcome to the gamla_pipulina wiki!

Here is documentation for the old functions that are used in the calculation of EBVs for icelandic dairy cattle.

A graphical representation of the program and its output is found [here](https://viewer.diagrams.net/?target=blank&highlight=0000ff&edit=_blank&layers=1&nav=1&title=gamla%20pipul%C3%B6gn.drawio#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fradgjafamidstod-landbunadarins%2Fgamla_pipulina%2Fmain%2Fgamla%2520pipul%25C3%25B6gn.drawio)

Some notes on fortran code are found [here](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/Fortran-memo)

Memo on the changes made to the observation file [here](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/Observation-file)

Order in which the old program was run for old milk yield calculation. Now a test day model is used - however the old code is still necessary for other traits.
1. [preppaprod.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/preppaprod.f)  
2. [codeherd.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/codeherd.f)  
3. [allped.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/allped.f)  
4. [codeid.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/codeid.f)
5. [getif](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/getif.f)
6. [hysplit.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/hysplit.f)