Code is written in fortran95 I think. There are some C functions that are used. Which are a problem since they don't work unless on some very old software that has to be maintained at LBHÍ

Sometimes each line begins with a number. That I think is leftover from fixed-form-fortran and can be used by `goto` statements for control flow. Unless there is a goto statement somewhere they do not have any practical function

`read (10, 239)` means to open connection 10 and use formatting declared in 239. This is the key to understanding the input  
`  239 format(i6,3(i4,i7,i4),i1,i6,i4,12i2,9i5,6i4)` this is the line for defining the format of some input. An integer of length 6, followed by 3x (i4, i7, i4) (each parity). etc. etc. 

* The code makes use of implied do loops `read(*, end=XX)` and control flow objects like `goto`. This is extremely confusing to read and care should be taken to document such instruments properly. It is discouraged to use in modern programming, case_when are more readable.