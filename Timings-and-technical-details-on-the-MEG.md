# HNP MEGIN Triux Neo

The FCBG HNP hosts a MEGIN MEG scanner. The scanner is located in building H4, on the first floor, and the documentation provided by the HNP [can be found here](https://meg-wiki.fcbg.ch/)

There are several key points to remember which may not be mentioned in the wiki in great detail, but can affect the analysis of your experimental data.

## Sampling rate

The sampling rate of the MEG at the base setting of 1000 Hz is not, in fact, exactly 1000 Hz. While this may be fixed in the future, the current sampling rate is actually 1000.49 Hz, leading to a difference of about 500 nanoseconds in the time between samples. Likewise the actual sampling rate when set to 2000 Hz is 2001 Hz. While this is not nearly enough to affect most data analysis, it does affect the frequency domain more strongly and should be noted.

For example, if a peak is expected (e.g. in a frequency tagging experiment) at 7 Hz the observed peak in the data will instead appear at 6.995 Hz. Coupled with the bin width of a Fast Fourier Transform (FFT), it is possible to observe peaks appear well below where they would be expected in the true data. This is especially the case at lower resolutions of the FFT (which is determined by the inverse of the sample length T), but appears even at higher resolutions.

## Trigger values

The triggers sent by the stimulus PC to the MEGIN trigger receiver are read in to the recording system and appear in the raw data along with the sensor outputs. These triggers can take values between 1 and 255, and use 8 channels to simultaneously deliver the byte.

The duration of the trigger can be set as low as 4-5ms without problems in the fidelity of the signal, but a key point to remember is that **the first sample of the trigger may not be the true value of the signal**. For example, if a trigger value of 15 is sent from the stimulus PC for 10 ms, the observed signal in some cases is `[14, 15, 15, 15, 15, 15, 15, 15, 15, 15]`. The first value when this happens is almost always 1 below the true value (problem with the first bit in the byte maybe?) and should be disregarded. It does not happen every time, but happens often enough to need correcting.

Previous issues with the trigger box have led to noisy signals as one, two, and sometimes three bits in the byte switch state between 0 and 1, but this has been since resolved.

## ProPixx Projector and timing

The ProPixx projector is a psychophysics-oriented display that offers a wide variety of refresh rates for stimulus display. Using normal display modes it supports:
 - 1080 x 1920 resolution at 120 Hz
 - 1280 x 720 resolution at 240 Hz

Additionally the projector can output at other refresh rates up to 1440 Hz provided black-and-white outputs are ok, however this requires some manipulation of the image signal using tools such as Psychopy. This is because the higher refresh rates are not directly supported by the graphics card and display standard of the computer. Instead, a single output from from the computer can be broken into quadrants and shown sequentially. Additional refresh rate gains are also made if each channel of the RGB is treated as a separate black and white image. See [The Propixx website for details on how to achieve the high-speed refresh modes](https://docs.vpixx.com/vocal/propixx-high-speed-projection-modes)

We have tested the refresh rate at 240 Hz and confirmed the timings to be largely accurate to within 0.5 ms [using this script](https://github.com/neurolingo-lab/syntax-FT/blob/main/scripts_testing/flicker_testing_mathieu.py). A full-screen white square was drawn every other frame on a black background and a photodiode was used to observe the flicker rate. Some variance exists in the timing but it is extremely small. **If frame-perfect timing is necessary for your protocol, I strongly encourage you to run this yourself to check again**.

