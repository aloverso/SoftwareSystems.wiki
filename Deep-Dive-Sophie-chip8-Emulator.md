Emulators are super fun, and are a great way to learn how low level logic is working when using any sort of device. For my deep dive, I emulated a chip8 because it was a fairly simple device with only 35 opcodes. I originally wanted to emulate the GameBoy, but that was a bit too ambitious for a one-week project with no prior experience.

I created a [powerpoint](https://docs.google.com/presentation/d/1cUPaZFHeHgZbrDpLtbFxFT5kd89qY_qyzvYYJSLjJ3I/edit?usp=sharing) and a working demo of the [chip8 emulator](https://github.com/aloverso/SoftwareSystems/tree/master/deep_dives/sophie_ch8_emulator) as my deliverable. The powerpoint will be summarized below.

***

### Steps
There are three key steps to emulation:
* Setup hardware
* Write fetch/decode loop
* Emulate opcodes

***

###Setup hardware
From the [chip8 datasheet](https://en.wikipedia.org/wiki/CHIP-8#Virtual_machine_description), we know that the chip8 has the following:
*4096 (0xFFF) byte of memory
*16 8-bit registers
*16 bit address register I
*16 bit program counter
*16 bit stack
*2 timers, counting down at 60hz
*Input with hex keyboard
*Display, resolution 64x32

We need to represent these in the code, like so:
```c 
typedef struct chip8{
    FILE * game;

    WORD opcode;
    BYTE gameMemory[memsize];
    BYTE registers[0x10]; 	//16 registers, 1 byte each
    WORD addressI;
    WORD programCounter;

    BYTE graphics[64 * 32];
    BYTE delay_timer;
    BYTE sound_timer;

    WORD stack[0x10];
    WORD stackPointer;
    BYTE key[0x10]; 		//pressed key
} C8;

```

We have to initialize the CPU after instantiating the hardware.
By convention, data is always loaded into memory at 0x200. The layout is:

* 0x000-0x1FF: Chip8 interpreter
* 0x050-0x0A0: Built in fontset
* 0x200-0xFFF: Program/work RAM

So in code, this would be a single initialize function.

```c
void chip8_initialize(C8 *chip8, char *name){
	chip8->game = fopen(name, "rb");
	if (!chip8->game){
		printf("Invalid game name\n");
		fflush(stdin);
		getchar();
		exit(1);
	}
	//Loading the specified game at memory location 0x200
	fread(chip8->gameMemory+0x200, 1, memsize-0x200, chip8->game);

	//Load fontset into first 80 bytes of memory
	for(int i=0; i<80; ++i){
		chip8->gameMemory[i] = chip8_fontset[i];
	}

	//Clearing graphics, stack, registers
	memset(chip8->graphics, 0, sizeof(chip8->graphics));
	memset(chip8->stack, 0, sizeof(chip8->stack));
	memset(chip8->registers, 0, sizeof(chip8->registers));

	chip8->programCounter = 0x200; //point pc to beginning of game file
	chip8->stackPointer &= 0;
	chip8->opcode = 0x200;
}
```

***

###Fetch/Decode loop

A binary .ch8 file looks like this:

```
0000000 026a 0c6b 3f6c 0c6d eaa2 b6da d6dc 006e
0000010 d422 0366 0268 6060 15f0 07f0 0030 1a12
0000020 17c7 0877 ff69 f0a2 71d6 eaa2 b6da d6dc
0000030 0160 a1e0 fe7b 0460 a1e0 027b 1f60 028b
```

Each byte represents part of an instruction for the CPU. These include jump/branch, add, subtract etc. type instructions. 

An opcode is 2 bytes, but on address in memory only holds 1 byte. What do we do??

To solve this:

```c
hip8->opcode = chip8->gameMemory[chip8->programCounter] << 8 | chip8->gameMemory[chip8->programCounter + 1];
```
In English, the above code shifts the byte at the current program counter over 8, then does an `or` operation with the next byte to get an 16bit/2byte opcode.

After successfully retrieving the opcode, we consult the [opcode table](https://en.wikipedia.org/wiki/CHIP-8#Opcode_table) to decide what to do next. In our code, it's basically a giant switch statement that juggles around memory as necessary.

We `and` each bit of the opcode with a mask to look at each bit separately. A fragment of this switch table looks like:
```c
        chip8->opcode = chip8->gameMemory[chip8->programCounter] << 8 | chip8->gameMemory[chip8->programCounter + 1];
        switch(chip8->opcode & 0xF000){
            case 0x0000:
                switch(chip8->opcode & 0x000F){
                    case 0x0000: // 00E0: Clears the screen
                        memset(chip8->graphics, 0, sizeof(chip8->graphics));
                        chip8->programCounter += 2;
                    break;

                    case 0x000E: // 00EE: Returns from subroutine
                        chip8->programCounter = chip8->stack[(--chip8->stackPointer)&0xF] + 2;
                    break;
                    default: printf("Wrong opcode: %X\n", chip8->opcode); getchar();

                }
            break;
```

***

###That's it!
An emulator basically needs:
* Input/output
* CPU
* Datamemory

We have basically initialized the CPU, then had a fetch/decode loop running infinitely while the game runs and moves memory around to make interesting happen on a screen. Use your new emulator to play all sorts of cool games like tetris and space invaders!

![demo](http://i.imgur.com/Miwdr1C.png)
