#Digital Signal Processors#

The goal of this deep dive is to delve into what digital signal processing is, some of the math involved in filtering, and how a DSP-chip can perform these calculations.

##What is Digital Signal Processing?##

Digital signal processing is the method by which we collect data from around us in the form of analog signals, convert them to ditigal signals, do work on those digital signals, and output them as analog signals again. This allows us to perform really quick calculations on data and easily transfer them to other systems.

Signal processing can best be explained through example, so [this ipython notebook] (http://nbviewer.ipython.org/github/aloverso/SoftwareSystems/blob/master/deep_dives/raagini_dsp_dive/SoftsysDSPDive.ipynb) goes through the basics of what a signal is, how we convert it to a wave of specific length and frequency, and how to convert that wave from the time domain into the frequency domain to filter it.

The conversion from the time to frequency domain is done using a Fourier Transform, which is based on the fact that any signal is made of a sum of sine and cosine waves of different frequencies. Once we know these frqeuencies, it's easy to alter them by cutting out high frequencies (Low Pass Filter), cutting out low frequencies (High Pass Filter) or leaving only a certain range of frequencies (Bandstop Filter).

##What's in  DSP chip?##
A digital signal processor contains mostly what one would expect in any processor: a program memory to store tasks, a data memory to store information, a computing engine to perform those tasks, and an input/output to connect to the outside world.

DSP's need to do fast-fourier transforms in real-time, which means they have really mad calculating technology. For example, they can do a multiply-accumulate operation to do extremely quick addition by stringing together a multiplier, adder, and accumulater register. The register's output feeds into the input of the adder, allowing the chip to perform many additions per clock cycle.

There is also an attached powerpoint that outlines this deep dive in presentation format.