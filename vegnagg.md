[vegnagg40](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/blob/main/vegnagg_40)

This is a short script that renames and cuts and pastes phantom parent groups (first 40 lines) from traits 1 through trait 5

It does seem that it doesnt really do anything, as it cuts the first 40 lines, then pastes them into the same file again. 

```
rm ff ff2  
head -40 trait1.txt>ff 
mv trait1.txt ff2
cat ff ff2 > trait1.txt
rm ff ff2
```