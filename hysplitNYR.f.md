This is a program to make herd year codes for conformation traits. 

It also includes some data quality steps. These should not be here, as programs should not mix data quality operations with the making of environmental codes. For discussion on how the hysplit function works, see [here](https://github.com/radgjafamidstod-landbunadarins/gamla_pipulina/wiki/hysplit.f)

The program works with the following columns from Rmain. Farm ID is hj, fix has 4 elements, 

```fortran
      open(09,file=pth//'conf.Rmain')
      1 read(09,'(10x,i7,36x,i4,i3,i1,i2)',end=2)hj,fix
```

hj is the Huppa ID number, fix has four elements:
1. fix(1) = i4 = running herd ID  
2. fix(2) = i3 = year of scoring  
3. fix(3) = i1 = lactation (takes the value 1 or 2)  
4. fix(4) = i2 = age at first calving in months

## Data quality filters  
This program has some data quality filters, which is not good to begin with, as all data quality steps should be in the same part of the program.  

```fortran
c...Her er aukasia vegna einhverra ruglfaerslana ur huppa.is
        if(fix(2).lt.94.or.fix(2).gt.(93+noyears))then
          fix(1)=0
          fix(2)=0
          fix(3)=0
          fix(4)=0
        endif
        if(fix(2).gt.0)then
c         if(fix(2).lt.85)write(*,*)'asklfjaklf',hj,fix(2)
          fix(2)=fix(2)-93
          dist(fix(1),fix(2))=dist(fix(1),fix(2))+1
          hjord(fix(1))=hj
        endif
```
It checks if year of scoring is less than 94 (scored earlier than 1994) or greater than 93+noyears. This is a sanity filter to check if there are observations with scoring in the future or before when linear scoring was implemented to begin with. If this is the case, it sets all elements in fix to zero (which means that records from that animals are not used). 

There is a further filter that checks the same thing as above, it recodes year of scoring as [o,noyear] by subtracting 93 from the year of scoring (which earlier was in `prepconf.f` subtracted by 1900. 

```fortran
c...code HY effect
c             STOP
        id=0
    3 read(09,'(53x,i4,i3,i1,i2)',end=4)fix
        ihy=0
        id=id+1
c...Her er aukasia vegna einhverra ruglfaerslana ur huppa.is
        if(fix(2).lt.94.or.fix(2).gt.(93+noyears))then
          fix(1)=0
          fix(2)=0
          fix(3)=0
          fix(4)=0
        endif
        if(fix(2).gt.0)then
          fix(2)=fix(2)-93
          ihy=fix(1)*100+dist(fix(1),fix(2))
c         print *,fix(1),fix(2),dist(fix(1),fix(2)),ihy
        endif
        hy(id)=ihy
```

Furthermore there is another quality filter on girth (bandmal) in the step where the herd-year fixed effect and the observation file is built. For clarity the whole of the loop is included below. 

The program loops through the conf.Rmain and does the same check as above for year of scoring. If it is illegal it is set to zero and not written out. It then loops through all linear scoring traits j for animal i. If the animal has a value of 0 for a linear scoring trait, all of the values for all traits is set to missing (-999, note that in DMU the missing code is different, it is user defined as a value, usually -9999.0 if i remember correctly)

```fortran
      do i=1,noani
        read(09,'(6x,i4,41x,i2,i4,i3,i1,i2,17f2.0)')
     +  by,sex,fix,tr
c...Her er aukasia vegna einhverra ruglfaerslana ur huppa.is
        if(fix(2).lt.94.or.fix(2).gt.(93+noyears))then
          fix(1)=0
          fix(2)=0
          fix(3)=0
          fix(4)=0
          do kk=1,17
            tr(kk)=0.
          enddo
        endif
        if(fix(2).gt.0)fix(2)=fix(2)-93
c       write(30,'(i4,i6,i1,i2)')fix(1),hy(i),fix(3),fix(4) 
c....old newprg starts
        iath=0
c...her er aukasia vegna bandmals sem er einhver rugltala i sumum tilfellum
c...her er tha breytt testi thannig ad nullad ut ef eiginl 2-8 eru i einhverjum tilfellum
c...null. 
        do j=1,17
          if(tr(j).eq.0)iath=1
        enddo
        if(iath.eq.1)then
          do j=1,17
            tr(j)=-999.
          enddo
          do j=1,4
            fix(j)=0
          enddo
        endif
        write(30,'(i4,i6,i1,i2)')fix(1),hy(i),fix(3),fix(4) 
        write(21,'(17f5.0)')(tr(k),k=1,17)
c...old filsplit.f
        write(26,'(i4)')by
        write(27,'(i1)')sex
c.........old newprg ends
      enddo
```
