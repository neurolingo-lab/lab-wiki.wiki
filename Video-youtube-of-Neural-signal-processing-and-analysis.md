*Work in progress*

# Video channel

The playlists below come from [Mike X Cohen](https://www.youtube.com/@mikexcohen1)’s YouTube channel. For each playlist, you’ll find the main points of each video. It is meant to be watched in order, progressing from beginner to more advanced topics. Most examples use EEG, but the math and logic apply to MEG.


## Playlist 1: Neuroscience Time Series Analysis (“[NEW ANTS #1](https://www.youtube.com/playlist?list=PLn0OLiymPak0t1moK3sn4Sl1seXlEOPHT)”)

**Overall goal.** Introduce foundational concepts in EEG signal analysis and motivate the use of advanced time-frequency methods in neuroscience.

1. **Neuroscience as source separation**: EEG/MEG recordings are mixtures of many overlapping signals. The core challenge is to separate meaningful neural sources from noise and artifacts.

1. **Origin, significance, and interpretation of EEG**: EEG reflects summed postsynaptic potentials from large neuronal populations. Knowing its biophysics sets realistic limits on interpretation.
1. **Overview of preprocessing steps**: Filtering, referencing, and artifact rejection clean raw data before analysis.      
Look at [[MEG data preprocessing pipeline|MEG-data-preprocessing-pipeline]] for an overview of the preprocessing MEG data that go through the basic sensor-space cleaning steps, then outline the preparation for source-space setup.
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

***

## Playlist 4: Synchronization (“[NEW ANTS #4](https://www.youtube.com/playlist?list=PLn0OLiymPak1wp4wMQ7tbYrtyFUatMVJs)”)

**Overall goal.** To explain the theory, methods, and pitfalls of measuring neural synchronization and connectivity.

1. **Four Things to Keep in Mind About Connectivity** : Connectivity measures reflect synchronization, but interpretation is limited by simplifications (bivariate vs. multivariate), volume conduction, choice of time vs. trial averaging, and lack of directionality.

1. **Volume Conduction and What to Do About It** : Volume conduction can create spurious connectivity between sensors. Always consider source localization or phase lag metrics to reduce false positives.
1.   **Intuition About Phase Synchronization** : Phase synchronization measures how consistently oscillations align across signals. It captures timing relationships beyond simple amplitude correlations.
1.   **Inter Site Phase Clustering (ISPC)** : ISPC quantifies phase consistency between sites across trials, revealing functional coupling between brain regions.
1.   **Surface Laplacian for Connectivity Analyses** : Applying a Laplacian transform reduces volume conduction effects, making connectivity estimates more spatially precise.
1.   **Phase Lag Based Connectivity** : By focusing on non zero phase lags, these measures avoid spurious synchronization caused by shared sources.
1.   **When to Use Phase Lag vs. Phase Clustering Measures** : Phase lag methods are safer against artifacts; phase clustering is more sensitive but riskier. Choose based on your research question.
1.   **Connectivity Over Time vs. Over Trials** : Time based connectivity shows continuous dynamics; trial based connectivity highlights stimulus locked effects. Each answers different questions.
1.   **Two Methods of Power Based Connectivity** : Power correlations can reveal co fluctuations in oscillatory strength, but must be interpreted carefully to avoid mistaking shared inputs for true coupling.
1.   **Granger Causality (Prediction)** : Granger causality tests whether past activity in one signal predicts future activity in another, offering a way to infer directionality — but with strong assumptions.
1.   **“Hubness” from Graph Theory** : Graph theory identifies hub nodes in brain networks, highlighting regions that coordinate widespread interactions.
1.   **When to Use Which Connectivity Method?** : No single method is “best.” The choice depends on your hypothesis, data quality, and whether you care about phase, power, or directionality.


***

## Playlist 5: Permutation-based statistics (“[NEW ANTS #5](https://www.youtube.com/playlist?list=PLn0OLiymPak1Ch2ce47MqwpIw0x3m6iZ7)”)

**Overall goal.** To introduce the logic, implementation, and advantages of permutation-based statistical methods for EEG/MEG data, and to compare them with traditional parametric approaches.

1. **The Basis of Statistics; Necessity and Levels of Statistics**: Statistics help us distinguish real effects from noise. Understanding descriptive vs. inferential levels is key to interpreting data meaningfully.

1. **Parametric vs. Nonparametric Statistics**: Parametric tests assume specific data distributions (e.g., normality); nonparametric tests like permutation methods don’t — making them safer for real-world neuroscience data.
1. **Permutation-Based Statistics**: Permutation testing builds a null distribution by shuffling data labels. It’s powerful, flexible, and doesn’t rely on assumptions about data shape.
1. **Multiple Comparisons and Limitations of Bonferroni Method**: Bonferroni correction is simple but overly conservative. It can hide real effects when many comparisons are made.
1. **Cluster-Based Multiple Comparisons Correction**: Cluster-based permutation tests group adjacent significant points, reducing false positives while preserving spatial/temporal structure — ideal for EEG/MEG analyses.
1. **Extreme Pixel-Based Multiple Comparisons Correction**: This method controls for multiple comparisons by focusing on the most extreme values across permutations. It’s stricter but can miss subtle effects.
1. **Illustrating Statistical Significance in Plots**: Visualizing significance (e.g., with shaded areas or asterisks) helps communicate results clearly — but must be done carefully to avoid misleading impressions.
1. **Subject- vs. Group-Level Analyses**: Subject-level stats reveal individual variability; group-level stats generalize findings. Both are essential for robust neuroscience conclusions.
1. **Error Bars and Guessing Significance**: Error bars show variability, but don’t always indicate significance. Statistical testing is needed to confirm real differences.
1. **Three Approaches for Group-Level Statistics**: You can average statistics, average data then test, or test each subject and combine p-values. Each has pros and cons depending on your hypothesis.
1. **Circular Inference (“Double-Dipping”)**: Using the same data to select and test effects inflates false positives. Avoid circular inference by separating selection and testing phases.
