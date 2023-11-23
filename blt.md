## Branch if less than (blt)
The blt instruction compares 2 registers, treating them as signed integers, and takes a branch if one register is less than another.

 ## C CODE  
``` C  
    if(i<n) goto L;

``` 
 ## MIPS CODE 
``` C                                           
    blt $s0, $zero, L          # Checks if $s0 is less than zero
```

## RISC-V CODE 
``` C                                           
    blt s0, zero               # Checks if s0 is less than zero
```