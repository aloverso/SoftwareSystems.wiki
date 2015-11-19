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

### 1. Loading the Kernel and LED

## Sprint 6 - Crying and Failing
**Tasks Failed:**

1. Put Minix on the Pi

2. Read GPIO output via Serial with fancy cable