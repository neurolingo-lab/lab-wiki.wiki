*Work in progress*

# Video channel

The playlists below come from [Mike X Cohen](https://www.youtube.com/@mikexcohen1)’s YouTube channel. For each playlist, you’ll find the main points of each video. It meant to be watched in the order, it's followed the beginner to more advanced topic.

## Playlist 1: Neuroscience Time Series Analysis (“[NEW ANTS #1](https://www.youtube.com/playlist?list=PLn0OLiymPak0t1moK3sn4Sl1seXlEOPHT)”)

**Overall goal.** Introduce foundational concepts in EEG signal analysis and motivate the use of advanced time-frequency methods in neuroscience.

1. **Neuroscience as source separation**: EEG/MEG recordings are mixtures of many overlapping signals. The core challenge is to separate meaningful neural sources from noise and artifacts.
1. **Origin, significance, and interpretation of EEG**: EEG reflects summed postsynaptic potentials from large neuronal populations. Knowing its biophysics sets realistic limits on interpretation.
1. **Overview of preprocessing steps**: Filtering, referencing, and artifact rejection clean raw EEG/MEG data before analysis.
1. **Signal artifacts (not) to worry about**: Not all artifacts matter equally; eye blinks and muscle activity need careful handling.
1. **Topographical mapping**: Scalp maps reveal spatial patterns but reflect sensor-level mixtures, not direct sources.
1. **Time-domain analyses (ERPs)**: ERPs expose time-locked responses; averaging hides trial-to-trial variability.
1. **Motivations for rhythm-based analyses**: Oscillations convey information beyond ERPs about ongoing cognition.
1. **Interpreting time-frequency plots**: These show how band power evolves over time, but require care.
   > * Bright regions indicate rhythmic power changes; not every feature is meaningful.  
   > * Time–frequency resolution trades off; you cannot see everything perfectly.  
   > * Task context, baselines, and comparison conditions guard against over-interpretation.

***

## Playlist 2: Static spectral analysis (“[NEW ANTS #2](https://www.youtube.com/playlist?list=PLn0OLiymPak2jxGCbWrcgmXUtt9Lbjj_A)”)

**Overall goal.** Teach the mathematical foundations and practical use of static spectral analysis with the Fourier transform.

1. **Time and frequency domains**: Signals can be described in time or frequency; frequency often reveals hidden structure.
1. **Sine waves**: Sine waves are the building blocks; any signal can be decomposed into a sum of sines.
1. **Complex numbers**: A natural way to encode oscillations with amplitude and phase together.
1. **Euler’s formula**: \(e^{ix} = \cos(x) + i\sin(x)\) links exponentials and sinusoids; it underpins Fourier analysis.
1. **The dot product**: Measures similarity; in Fourier analysis, it quantifies how much of a frequency is present.
1. **Complex sine waves**: Simplify computations and capture amplitude and phase.
1. **The complex dot product**: Extends the dot product to complex numbers for precise frequency extraction.
1. **Fourier coefficients**: Give the strength (amplitude and phase) of each frequency.
1. **Frequencies in the Fourier transform**: Sampling rate and signal length define frequency bins.
1. **Positive and negative frequencies**: Negative frequencies mirror positives and carry phase information.
1. **Accurate scaling of Fourier coefficients**: Proper scaling ensures meaningful amplitudes.
1. **Perfection of the Fourier transform**: The transform is exact; no information is lost with a proper inverse.
1. **Inverse Fourier transform**: Reconstructs the original signal from its frequency components.
1. **Frequency resolution and zero padding**: Resolution depends on signal length; zero padding interpolates the spectrum for smoother plots without adding information.
1. **Estimation errors and Fourier coefficients**: Noise and finite data length introduce variability that must be considered.
1. **Signal nonstationarities**: Real signals change over time; this distorts static spectra and motivates time-frequency methods.
1. **Welch’s method for smooth spectra**: Segmenting and averaging reduces variance, yielding more stable power spectra.

***

## Playlist 3: Time-frequency analysis (“[NEW ANTS #3](https://www.youtube.com/playlist?list=PLn0OLiymPak2BYu--bR0ADNBJsC4kuRWs)”)

**Overall goal.** Teach theory and implementation of time-frequency methods for neural signals, with emphasis on wavelet convolution and alternatives.

1. **Morlet wavelets in time and frequency**: Localize signals in both domains; width sets the trade-off.
1. **Convolution in the time domain**: Slide and multiply a filter to reveal matches over time.
1. **Convolution as spectral multiplication**: In frequency, convolution becomes multiplication; FFTs make it fast.
1. **Complex Morlet wavelet convolution**: Captures amplitude and phase of oscillations.
1. **Convolution coding tips**: Use FFT-based convolution, padding, and good parameter choices.
1. **Averaging phase values**: Use circular statistics; arithmetic means can mislead.
1. **Inter-trial phase clustering (ITPC/ITC)**: Quantifies phase consistency across trials.
1. **Parameters of Morlet wavelets (time-frequency trade-off)**: Wavelet width controls time vs frequency precision.
1. **Stationarity assumption of wavelet convolution**: Assumes local stationarity; violations bias results.
1. **The 1/f structure of neural spectra**: Distinguish background 1/f from true oscillations.
1. **Baseline normalization of time-frequency power**: Highlights task-related changes and controls global power shifts.
1. **Scale-free dynamics via DFA**: Detrended fluctuation analysis tests long-range temporal correlations.
1. **The filter–Hilbert method**: Band-pass filter then Hilbert transform to extract amplitude and phase.
1. **Short-time Fourier transform (STFT)**: Windowed Fourier analysis as another TF method.
1. **Comparing wavelet, filter–Hilbert, and STFT**: Each has trade-offs; pick based on goals and constraints.
1. **Multitaper method**: Multiple orthogonal tapers reduce spectral variance and improve stability.
1. **Within-subject, across-trial regression**: Links neural dynamics to behavior or trial variables.
1. **Temporal resolution vs precision (pre and post convolution)**: Convolution changes temporal precision; interpret timing carefully.
1. **Separating phase-locked and non-phase-locked power**: Decompose evoked vs induced components.
1. **Edge effects, buffer zones, and epoch length**: Convolution introduces edges; use buffers and appropriate epoch durations.


[Video of Neural signal processing and analysis](https://github.com/neurolingo-lab/lab-wiki/wiki/Video-youtube-of-Neural-signal-processing-and-analysis)