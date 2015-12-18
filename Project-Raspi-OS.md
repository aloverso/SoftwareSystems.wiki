## FINAL
[View our presentation](https://docs.google.com/presentation/d/1KcVODY3Bz0wwpP2_ySXiIo7kfaCRkcswHA8EwpAhRBQ/edit?usp=sharing)

[Watch our demo video](https://www.youtube.com/watch?v=jyQzcuLt2gA)

## Sprint 4 - Get a Basic Kernel Running

**Tasks Completed:**

1. Do individual OS research to understand more fully what an OS is and what components it should contain

2. Follow [this tutorial](http://wiki.osdev.org/Raspberry_Pi_Bare_Bones)

3. Download a lot of dependencies and the GCC source, and rebuild GCC to cross-compile for Raspi (ARM)

4. Install QEMU fork for Raspi and test out basic "Hello, Kernel World!" kernel from the tutorial

We also tried for a long time to boot our "Hello, Kernel World!" kernel onto baremetal Raspberry Pi.  QEMU ran from a `.elf` file, but we needed a `.img` file to replace the `kernel.img` file on the Raspbian SD card.  We eventually found that this can be created through the line:
```
arm-none-eabi-objcopy myos.elf -O binary kernel.img
```

(`arm-none-eabi` is our cross-compiler)

From there, we struggled for a long time about why the OS wouldn't boot onto the Pi and display our text - it wouldn't do anything but display the Rainbow Screen of Death, no matter what we tried.  We eventually realized that this was because our kernel was printed the text via uart (standard output).  It needs to have some kind of video component to actually print to the screen via HDMI or something similar.

## Sprint 5 - Honing It

**Tasks Completed:**

1. Prove that the kernel loads onto bare metal by toggling the GPIO pins and blinking the LED

2. Hone the shell command system

3. Attempt to connect to standard output on the Raspi via serial cable and putty

4. Get our file structure working, get it consistent, improve our Makefile

**Tasks Failed:**

1. Put Minix on the Pi

2. Read GPIO output via Serial with fancy cable

### Loading the Kernel and LED

After we figured out why we couldn't see anything when we tried booting on baremetal, we wanted to prove that we were, in fact, actually successfully loading our kernel.  To do this, we learned how to toggle the onboard green LED built into the Pi, so that our kernel flashed the LED to signal that the OS was properly loading and working.

After some research, we found an example that showed how to define the GPIO pins, and how to send signals to flash it on and off.  This was successful after figuring out which GPIO definitions to use for our Pi 2.  The final definitions are included in the [`gpio.h`](https://github.com/aloverso/SoftwareSystems/blob/master/os/include/gpio.h) file.

From there, we decided it would useful to wrap the LED functions in a nice library that could eventually be called from command line in our OS.  This is when we created `led.h` and [`led.c`](https://github.com/aloverso/SoftwareSystems/blob/master/os/include/led.c), which initializes the LED to be written to, and then contains a blink function that will blink the LED once at a given frequency.  This is intended to be called within a while loop so that it blinks repeatedly.

The blink function looks like this:
```
// frequency is number of blinks per second
void led_blink(volatile unsigned int *gpio, float freq)
{
    int32_t counts = 1000000 / freq;
    freq++;
    delay(counts);
    // turn led OFF
    gpio[LED_GPCLR] = (1 << LED_GPIO_BIT);

    delay(counts);

    // turn led ON
    gpio[LED_GPSET] = (1 << LED_GPIO_BIT);
}
```

One interesting thing to note here is that it takes the frequency and divides by a million to figure out the delay.  This is because we determined through trial and error that calling our delay function for one million counts is approximately half a second, so a frequency of one will blink once per second (approximately) - on for half the time, off for half the time.

We actually had some difficulty getting the `int_32 counts = 1000000 / freq;` line working.  This is because, as we found, using things like division requires the `libgcc.a` archive.  We had a lot of difficulty figuring out why our linker wasn't able to find that file, but eventually remembered that it was because we needed to link not to the usual location of `libgcc.a`, but the location of the the file for our specific cross-compiler.  We were able to link this in our linking portion of our Makefile like this:
```
myos.elf: *.o
	$(CC) -T linker.ld -o $@ -ffreestanding -O2 -nostdlib *.o -L~/opt/cross/lib/gcc/arm-none-eabi/4.8.4 -lgcc
```
The `-L` option gives the directory of our cross-compiler's libgcc location, and then we use the `-lgcc` command to specify which library we're looking for.  This also needs to be at the end of the line, we learned - it can't be stuck in the middle of the command.

### Shell Improvements

After we had our kernel printing "Hello, world!" to the screen, we wanted it to behave more like the typical command-line-interface you might find in a Linux system.  This required a couple steps.  What we needed was a way to store not each character individually as it is entered, but the entire command until the user presses enter.  We did this by creating an 80-character array, and each character that gets entered into UART gets stored into the array.  Then, when we detect a carriage return ('\r' in C), we reset the array back to no characters, and parse whatever was in there.  Our goal is to create a calculator program that will open a process if "calc" is typed as a command, so if enter is pressed, we test if the command is "calc" and if so, start a new program.

We also added a line of code to print a `>` character at the beginning of every line after enter is pressed, distinguishing between output and user input, and making the "terminal" look more legitimate and recognizable.

The next thing we implemented was backspace, so that instead of printing an unreadable ASCII backspace character, it would actually delete the previous character in the command.  We did this by testing if the character entered was either Backspace or Delete (ASCII codes 127 or 8).  If it is, we move the cursor back by one place and rewrite that slot with a space character, thus "erasing" the previous character in the display, and then moving back once again, ready to rewrite the space character.  Then, we change the values in our array to match the display by rewriting the last character entered into the array with a null character.

### USB-TTL Serial Cable
:-1: :cry: :sob: :disappointed: :-1:

The USB-TTL cable connects to the Power, Ground, TX, and RX pins on the Pi and to a USB port on our laptop.  When we load the default Raspbian image into the SD card, the cable works and we can connect to the Pi terminal via PuTTY through the serial COM port.  From this, we know that the cable works and we're connecting it to the right pins.

However, nothing showed up on the terminal when we booted our own kernel onto the Pi.  So, with Raspbian running a script on the Pi, we scoped the TX/RX pins to see what the packets it was sending looked like.  Our script printed "hello, world" to the screen once per second, and we saw a small spike in the voltage from the TX pin every second.

However, when we scoped the pins while our own kernel was printing, there were no spikes.  What this told us is that the problem is in our software, and it's not actually transmitting across the pins.  Our other guess was that it was transmitting some kind of raw format that was unreadable through the USB or through PuTTY, but it seems like it's just not sending anything at all.

Our process for solving this is looking into the lines of code that are actually controlling these pins, and trying to understand what they mean, what they are doing, and how they can be changed to achieve our goal.

## Sprint 6 - The Home Stretch

### UART Things

After much trial-and-error, we figured out the problems we were having with our USB-TTL connection:

##### Base Address
As it turns out, different RaspberryPi models have different peripheral base addresses. We had been using a base address of `0x20000000` when the correct base address for our RaspberryPi model (RasPi 2B) was `0x3F000000`.  (This change in base address in our model was due to a change in ARM processor -- ARMv6 to ARMv7.) Because of this, all of our register addresses were inherently wrong. We were able to fix this by substituting in the correct base address.

##### UART vs. mini-UART 
The RaspberryPi has two UARTs: one that is internal, and one that is external (the mini-UART).  Only the mini-UART can be accessed by the GPIO pins. Because we had been using the internal UART, we were able to successfully emulate our kernel using QEMU, but were not able to run it on the RaspberryPi and communicate with it via PuTTY.  In order to switch over to the mini-UART, we had to update the addresses of the registers we were accessing (on top of the base address change).  We were able to do this by referencing the [data sheet](http://www.farnell.com/datasheets/1521578.pdf) for our particular ARM peripherals.

### Sample Calculator Program
In order to demonstrate the effectiveness of our OS, we wrote a sample calculator program that runs when the user types `calc`, then presses enter in the command line. The OS then "launches" the calculator application, which runs inside of a while loop that checks that the user hasn't typed `quit`.

The main challenge of the calculator program was converting character arrays into integers to do math, then converting the results of the arithmetic back into a string for displaying over `uart_puts`. Also, as our OS doesn't currently have memory management, we don't have access to functions like `malloc` or `free`. In order to pass the results around various functions, we pass things around by reference.

Below is what the convert to string function looks like--instead of returning a char array, we pass the `res[]` array into the function to modify by reference:
```
void convert_to_str(int int_in, unsigned char res[]){
	int j = 0;
	int cur_num = 0;
	int k = 0;
	char temp;
	while (int_in > 0){
		cur_num = int_in % 10;
		int_in = int_in/10;
		res[j] = cur_num + '0';
		j++;
	}
	res[j+1] = '\0';
	j--;
	while (j > k){
		temp = res[k];
		res[k] = res[j];
		res[j] = temp;
		k++;
		j--;
	}
}
```
The `convert_to_string` function works by taking the number in the ones place in the input integer, converting the number to a string, then appending to the `res` char array. In the next step, we divide the input integer by 10 to get the next number in the char array. Since we add elements to the char array by going from the smallest place to the largest, we have to invert the char array at the end, which is done by using conventional inverse string logic.

The `convert_to _int` function is a bit easier, since we can directly return an integer from these functions:
```
int convert_to_int (unsigned char instr[]){
	int i = 0;
	int res = 0;
	while (instr[i] != '\0'){
		res = res*10;
		res += instr[i] - 48;
		i++;
	}
	return res;
}
```
The `convert_to_int` function takes the first character of the input char array (`instr[]`), converts it to an int by subtracting 0 (ASCII code 48), then stores the value in `res`.  For each subsequent character, `res` is multiplied by 10 (to move the previous value one decimal place to the left), and the new value is added to `res`.  This continues for the length of the input array, and the function returns the resulting int value.

Both functions were interesting to write, since there was quite a bit of brain twisting involved to find the correct logic for what we needed to do.

Our full calculator code can be viewed [here](https://github.com/aloverso/SoftwareSystems/blob/master/os/include/calc.c) for more detailed information.

### Interrupt Handling

At this point, we have a fully functional calculator, and an LED that can blink at different frequencies. The final step was to make it seem like they were happening at the same time. Processors can't actually multitask, but we can simulate multitasking through timing, scheduling, and interrupts. 

We chose to implement an interrupt routine around the UART transmission, because in general a processor uses an interrupt-driven UART handler. This involved setting up an interrupt in the assembly bootloader code. When an interrupt is triggered on a configured register, the assembly creates a stack to save our current position and data, and jumps to the interrupt handler. Once the interrupt is handled, the stack is unwound and we resume from where we stopped.

The while loop runs the LED-blinking at a certain frequency. Once the user types something, the processor sees that data is available on the UART register, and interrupts the main loop. In the interrupt handler, the data (characters) are put into a buffer and read. If there's something to interpret, we process the data. 

In the general mode, the shell echoes what the user typed or accepts a number as a frequency to blink the LED. For example, if the user types 2, the LED blinks 2 times per second. In calculator mode, parsing the input means putting the characters into a calculation string, and pressing enter outputs the calculation. 

Because we have implemented an interrupt routine, the Raspberry Pi seems to run these calculations while also blinking the LED.

## How To Run Our OS from Scratch

1. Follow [this tutorial](http://wiki.osdev.org/GCC_Cross-Compiler) to create a GCC Cross-Compiler with `arm-none-eabi` as the target

2. Clone our repository.  Right now, it works on a Raspberry Pi 2 Model B, in terms of the register addresses.  You can probably make it work on a Pi 1 by changing all base address that start with `0x3F` to start with `0x20` instead - the base address for a Pi 1.  Leave the rest of the address the same.  Additionally, if you want to run it in an emulator like QEMU, it needs different base addresses and cannot access the mini-UART.  Follow [these instructions](http://wiki.osdev.org/Raspberry_Pi_Bare_Bones#Testing_your_operating_system_.28QEMU.29) to install a fork of QEMU that supports Raspberry Pi.  Then, in our code, in [`os/include/gpio.h`](https://github.com/aloverso/SoftwareSystems/blob/master/os/include/gpio.h) there is a variable called `BAREMETAL`.  Toggling this to 0 will let it be run on QEMU, a value of 1 will let it be run on baremetal Pi.

3. Run [`os/comp.sh`](https://github.com/aloverso/SoftwareSystems/blob/master/os/comp.sh), a simple script that invokes our makefile and creates a binary file of the kernel.

4. If you want to run QEMU, you can use the `myos.elf` file that gets created by the Makefile.  Simply run the [`os/run_qemu.sh`](https://github.com/aloverso/SoftwareSystems/blob/master/os/run_qemu.sh) to start QEMU and interact with the OS in terminal.

5. If you want to run it on baremetal Pi, there are some additional steps to follow.  First, obtain a USB-TTL Serial cable like [this one](https://www.adafruit.com/products/954) and connect it to the Pi 2 [with these pins](http://wiki.osdev.org/images/3/36/ARM_RaspberryPi_serial.jpg).

6. Then, get a micro-SD card (and adapter for your computer, if necessary).  Boot [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) onto it.  For this project, we used Raspbian Jessie.  Use a program like WinDiskImager to write the download file to the SD card.  Then, delete `kernel7.img` from the SD card.  We deleted some additional unnecessary files as well, such that our SD card contained only the following that are necessary:
```
overlays (folder)
bootcode.bin
cmdline.txt
config.txt
fixup.dat
fixup_cd.dat
issue.txt
kernel.img
start.elf
start_cd.elf
```

Next, you need to create a new `kernel.img` file to put onto the SD card as a replacement.  This can be easily done from the `myos.elf` file already created.  Use the cross-compiler to make the new file:
```
arm-none-eabi-objcopy myos.elf -O binary kernel.img
```
You can then copy and replace the `kernel.img` file on the SD card.

Insert the SD card into the Pi, and connect the USB-TTL cable to the correct pins and to your computer.  Use device manager to see the COM port number of the cable, and then open a program like PuTTY.  Choose the "Serial" option, and type the right COM port number.  Make sure that the baud rate is set to 115200.  Then, hit enter and you should be ready to go!