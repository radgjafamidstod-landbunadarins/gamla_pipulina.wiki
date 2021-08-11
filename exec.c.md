This is a program to send commands into the command line from within fortran. This is used in some programs, codeherd.f, allped.f and codeid.f

Should be discarded and done differently as this is some ancient code that cannot be compiled on modern linux setups. The operation that these snippets do are easily done in fortran code or in a shell script. 

It is used in the code in conjunction with "call" command, which is to call a subroutine in fortran. Cannot get my head around how this works, since the exec subroutine is not declared in the program so I do not understand how it knows what it is call'ing