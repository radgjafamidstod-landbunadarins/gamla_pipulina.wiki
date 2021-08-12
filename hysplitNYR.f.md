This is a program to make herd year codes for conformation traits. 

It also includes some data quality steps. These should not be here, as programs should not mix data quality operations with the making of environmental codes. 

The program works with the following columns from Rmain. Farm ID is hj, fix has 4 elements, 

```fortran
      open(09,file=pth//'conf.Rmain')
      1 read(09,'(10x,i7,36x,i4,i3,i1,i2)',end=2)hj,fix
```
