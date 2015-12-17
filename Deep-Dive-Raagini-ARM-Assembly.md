#A Beginner's Guide to ARM Assembly

##Some Definitions
* **Machine Language** – encodes instructions as binary sequences 
* **Assembly Language** – allows ML to be written textually
* **Assembler** – translates between AL and ML
* **Instruction Set Architecture (ISA)** – a ML design specific to a certain processor
Most PCs use the x86 architecture, while the XBox, Wii, and (until recently) Apple Macs use PowerPC. ARM is used by iPhones, NintendoDS, RasPis, and other systems that are small and need to efficiently utilize their hardware.

##Example Program
We looked at an assembly program that adds the numbers from 1-10. In C, it would be the following:  

`int total = 0;`    
 `int i;`    
 `for (i = 10; i > 0; i--){`    
 `     total += i;`    
`}`  

In Assembly,   
 

