# Jump Instruction in MIPS

![1](https://github.com/01sharanshetty/RISCV5-Arch_Lec4/assets/126483491/66fa7c31-19aa-41c0-938e-2e0150ff1fdc)

* Using J instruction, we cannot jump anywhere in the memory space
* We can specify a range given in 26 bits
* This 26 bit address is taken as a word address
* So effectively in word it will be 28 bits
* Hence jump within a segment will be 2 power 28 i.e 256MB



* With 32 bits we can get 2 power 32 i.e 4GB of memory
* 4GB space is divided into segments of size 256MB each

![image](https://github.com/01sharanshetty/RISCV5-Arch_Lec4/assets/126483491/5c951116-5408-4388-8d10-7cc75c7f5121)

* Say for example if the current instruction is in segment 2, then we can jump to any instruction within that segment 2.
* An exception for this includes whenever there is a jump for the last word in the segment
* Because as the initial value PC=PC+4, jump will occur to the next segment


# Jump Instruction in RISC V 


1) Jump and link

![image](https://github.com/01sharanshetty/RISCV5-Arch_Lec4/assets/126483491/25fcab79-5fda-48bf-830f-0e0e130175a1)

![image](https://github.com/01sharanshetty/RISCV5-Arch_Lec4/assets/126483491/ff7f3383-1967-40ec-ac3e-d658d2a47725)


![image](https://github.com/01sharanshetty/RISCV5-Arch_Lec4/assets/126483491/d3a3e9e9-68b1-4372-a4ee-e966fd148594)


2) Jump and link register


