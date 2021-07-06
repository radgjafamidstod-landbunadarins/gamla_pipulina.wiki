Here is a note on the changes made to the observation file through the pipeline, name changes and formatting changes. 

Format of Wxx0 (output of [preppaprod.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/preppaprod.f): format(i6,3(i4,i7,i4),i1,i6,i4,12i2,9i5,6i4,3(i4,i2)) = 46 columns  
Format of Wxx2 (output of [codeherd.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/codeherd.f)): format(i6,3(i4,i7,i4),i1,i6,i4,12i2,9i5,6i4) = 40 columns  (last 6 columns, calving month and year for lactations 1:3 dropped).  
Format of Rmain (output of [codeif.f](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/codeid.f): format(i6,a149) (only added running number) = 41 columns (running ID added)
