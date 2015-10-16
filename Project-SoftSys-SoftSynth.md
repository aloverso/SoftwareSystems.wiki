## We Built This Circuit

We followed the [Instructables instructions](http://www.instructables.com/id/Arduino-Audio-Output/) for building our synthesizer.  Conveniently, it was already organized into steps that allowed for easy incremental testing, because at each step we could send a ramp wave or sine wave through our circuit and view the output, comparing the changes to the original input signal to see whether it was changed as we expected.

**Circuit Diagram**

![](https://github.com/aloverso/SoftwareSystems/blob/master/synth/Circuit_Final.png?raw=true)

The following are the components of our circuit:

**DAC**

DAC stands for "digital to analog converter."  This component converts the Arduino digital output to an analog waveform (since the Arduino doesn’t have analog output capabilities).

**DAC Buffer**

A buffer to protect the DAC, which is sensitive to loads.  Driving the speaker directly from the DAC would distort the signal.

**Lowpass Filter**

A filter to smooth out the DAC signal so that there’s less noise and we get a smoother sound.

**Signal Amplitude**

A potentiometer to control the amplitude of the signal, which acts as the volume control.

**Amplifier**

This component increases the current so we can drive the speaker.

**DC Offset**

This section of the circuit is responsible for shifting our signal, which is currently centered around 2.5 V, to being centered around 0V so that it oscillates the way that most audio signals do, and sounds right.

**Output**

A speaker to play our beautiful tones/tunes.

**LEDs**

Light up in time with the music for added effect.


## Domo Arigato Mr. Arduino

**Interrupts**

Arduino interrupts allow you to pause what you are doing in your main loop() function and jump to a special function called an "interrupt routine."  Once this routine is done you come back to where you left off in the loop().  

We set up two interrupts, one to run very fast, and one to act as a metronome, ticking a counter each eighth of a second.  Every eighth of a second, it increments a counter, and we have the note durations coded such that every time the note duration is reached (i.e. a quarter note = two counts), we change the note by changing the frequency of timer0, which controls how fast the next sine wave value is sent to the Arduino.  This changing frequencies is what generates new note tones.

**Note Frequencies**

We looked up the [characteristic frequencies of musical notes](http://www.phy.mtu.edu/~suits/notefreqs.html) and stored these values as constants in our code so that we could easily refer to them later when building songs.

**Creating Songs**

To create songs, we programmed the Arduino to output different note frequencies for different lengths of time.  We looked up some songs to find the notes and durations, translating from piano sheet music or other sources.  We then compiled them into our program to play such songs as [Hedwig’s Theme](https://www.youtube.com/watch?v=zCNHVMIYqiA) and the [Mario Theme Song](https://www.youtube.com/watch?v=mnipB_8Br8U).

**LEDs**

We set up an LED on each remaining Arduino output pin, which allowed us to have 12.  We then assigned each LED specific notes to light up along with, adding an extra dimension to our final product.


## Time Keeps on Slippin (slippin, slippin) into the Future Work

One of our original plans for a project was to create a keyboard that could input notes, which you would hear processed in the synthesizer and outputted from our circuit.  We planned to do this using a MakeyMakey, which allows you to receive signals from objects like bananas.  As we attempted this however, we found that our particular MakeyMakey model could not be reprogrammed, so we did not have enough output pins to make this possible.

Also, we learned a lot about circuit design and construction.  We spent a lot of time constructing and debugging the circuit, and having issues with the final DC offset of our signal.  Redesigning the circuit to a neater and more debuggable state fixed these problems, but we learned about the importance of neatness and how it can affect your circuit.

If we had more time for this project, we would have liked to do some kind of human input into the circuit.  Revisiting banana keyboards, or maybe even just buttons, which would allow the user to press something to input notes and hear output from our synthesizer.  We looked briefly into Arduino libraries to read from a laptop keyboard, but we didn’t have time to pursue that route much further.  However, it would be cool, in the future, to let the user interact with the keyboard instead of passively sending it preprogrammed notes.
