# Intro
The raw MEG signal is noisy and contains many unwanted components such as head and body movement, eyeblink, and heartbeat. It is necessary for all types of analysis to first remove these components as much as possible. With the “cleaned” signal, one can readily perform sensor-space analysis. For source-space analysis, several extra data files need to be prepared in conjunction with the T1 MRI scan. This document will first go through the basic sensor-space cleaning steps, then outline the preparation for source-space setup. There are many different options for each step and people can have their preferences. The pipeline below is my preferred one, and you are free to choose yours as long as the choice is justified. You can explore different options on the MNE website: https://mne.tools/stable/index.html
# Cleaning raw data in sensor-space
In order to clean the MEG signal, you will additionally need some system or site-specific information: the calibration file for maxfiltering sss_cal.dat, the cross-talk information ct_sparse.fif, and names of known bad channels (these could change over time, make sure to check with the MEG engineers). Overall, it is good practice to plot out the signal after each step to inspect the effect. Also, it is worth temporarily saving some intermediate data files because you might want to go back to a certain step but not necessarily start all over again.
1. Filter out continuous Head Position Indicator (cHPI) signals if cHPI is used. cHPI signals are very noisy and you cannot unnoticed it. The following code snippet shows the default setting after reading in the raw data. Note that the two lines computing and writing head positions are not necessary for this purpose, but needed if you want to align the sensor coordinates across participants (see step 3). The filtering will take a while.

```python
raw = mne.io.read_raw_fif(<your raw file>, allow_maxshield=True, preload=True, verbose=True)
chpi_amplitudes = mne.chpi.compute_chpi_amplitudes(raw)
chpi_locs = mne.chpi.compute_chpi_locs(raw.info, chpi_amplitudes)
head_po = mne.chpi.compute_head_pos(raw.info, chpi_locs, verbose=True)
mne.chpi.write_head_pos(megfile.replace('.fif', '_head_pos.pos'), head_po)
raw = mne.chpi.filter_chpi(raw, include_line=True, t_step=0.01, t_window='auto', ext_order=1, allow_line_only=False, verbose=None)
```

2. Automatically detect bad and flat channels and remove them. You are not really removing the signals from the data, but rather mark them as bad so that MNE knows in later processing steps that they shall be ignored or interpolated.
```python
raw_check = raw.copy()
auto_noisy_chs, auto_flat_chs, auto_scores = find_bad_channels_maxwell(raw_check, cross_talk=ct, calibration=cal, return_scores=True, verbose=True,)
print(auto_noisy_chs)
print(auto_flat_chs)
bads = badchan + auto_noisy_chs + auto_flat_chs
raw_check.info["bads"] = bads # mark bad channels
```
3.	Apply MaxFilter for signal-space separation (SSS). Note that the bad channels are not automatically marked in the filtered signal, therefore need to be marked again. The following lines apply SSS to signal with cHPI recording and aligns sensor coordinate to an average head, the latter recommended if you want to perform averaging across participants in sensor space. If no cHPI was recorded, you do not need to pass the head_pos parameter. If you don’t need the alignment, the destination parameter is also not needed. After SSS, you can also plot the signal, inspect it, and mark intervals where you think the subject made movements that might contaminate the recording (first press <A> to enable editing and adding annotation). Note that this movement removal should be performed BEFORE band-pass filtering, because movements can be more easily identified.
```python
raw_sss = mne.preprocessing.maxwell_filter(raw_check, cross_talk=ct, calibration=cal, head_pos=head_po, destination=avg_head, extended_proj=raw_check.info["projs"], verbose=True)
raw_sss.info["bads"] = bads # write bad channel information to SSS data, otherwise the info is lost
raw_sss.plot() # remove big movement by visual inspection
```
Optional, untested: you can also use the empty room recording at this stage to remove more noise.  
Prepare Empty Room Data: Use maxwell_filter_prepare_emptyroom(raw_er, raw) to inject necessary metadata (like bad channels and head coordinate frames) from the experimental data into the empty room recording.  
Compute Projections: Generate spatial signal processing (SSP) projections from the prepared empty room data using mne.compute_proj_raw(raw_er, n_grad=3, n_mag=3, meg="combined").  
Then add these projection to the mne.preprocessing.maxwell_filter with the extended_proj argument. Please test it and confirm whether that helps or not (and the influence of n_mag and n_grad parameters)!   
4.	Bandpass filter to a frequency range that suits your need. I use 0.1 to 40Hz. I additionally plot the filtered signal in both time and spectral domain for sanity check, as well as to compare with results after ICA. PSD and topography from one participant is shown here.
```python
meg_picks = mne.pick_types(raw_sss.info, meg=True)
raw_fil = raw_sss.copy().filter(0.1, 40, picks=None, filter_length="auto", _trans_bandwidth='auto', h_trans_bandwidth='auto', n_jobs=-1, method="fir", iir_params=None, phase="zero", fir_window="hamming", fir_design="firwin", skip_by_annotation=("edge", "bad_acq_skip"), pad="reflect_limited", verbose=True)
events = mne.find_events(raw_fil, stim_channel = 'STI102', min_duration=0.005)
spectrum = raw_fil.compute_psd(fmin=0, fmax=50)
spectrum.plot()
bands = {'Delta (0-4 Hz)': (0, 4), 'Theta (4-8 Hz)': (4, 8), 'Alpha (8-12 Hz)': (8, 12), 'Beta (12-30 Hz)': (12, 30), 'Gamma (30-45 Hz)': (30, 45)}
for ch_type in ['mag','grad'][1:]:
    spectrum.plot_topomap(bands=bands, ch_type=ch_type, 
                         normalize=True, sensors=True, contours=0, 
                         extrapolate='local', res=64, size=1, 
                         cmap='jet', cbar_fmt='auto')    

raw_fil.plot(events) # trigger events are marked as vertical lines through all channels.
```
![image](https://github.com/user-attachments/assets/1e290c52-3a47-4bd9-b88c-97f96a8bd58e)

5.	Remove EOG and EKG signals by ICA. There are automatic methods for this step but I usually do it manually. The following code snippet computes ICA and displays the time course and topography of components that explain 99.9% (default) of the variance, usually around 70 components in total. You can left-click on the time course of components that need to be removed (they will turn grey, left-click again to unselect), and the unwanted components will be automatically saved when you close the window. Note that ICA can be sensitive to artifacts such as movements and edges, therefore if you see awkward results here (e.g. exceptionally big fluctuations, discontinuity) you might need to go back and mark bad intervals more rigorously. It’s also good practice to visually inspect the time- and frequency- domain signal and compare with those before ICA. If you are happy with the results, save both the ICAed signal and the ICA components, the latter can be useful for preparing the sources space analysis. The figure shows the topography and the time course of ICA components from the example participant. You can tell from either plots that components ICA003 and ICA004 are typical of EKG and eyeblink patterns--they serve a good cross-reference, but often there are later (smaller) components that have typical EOG/EKG time course but not typical topographies. These components should also be removed.
```python
percentcut_bothside, n_components, method, decim = 10, None, 'picard', 4
tstart= raw_fil.times[0] + raw_fil.times[-1]*(percentcut_bothside/100)
tstop = raw_fil.times[-1]- raw_fil.times[-1]*(percentcut_bothside/100)
# compute ICA from BPF data from ICA-appropriate band (1-40Hz), but later apply to data filtered with desired BFP
raw2 = raw_sss.copy().filter(1, 40, l_trans_bandwidth=.1, h_trans_bandwidth=1., n_jobs=n_jobs).crop(tstart, tstop)
ica = mne.preprocessing.ICA(n_components=n_components, method=method, random_state=23)
ica.fit(raw2, picks=meg_picks, start=None, stop=None, decim=decim, reject=None, reject_by_annotation=True, flat=None, verbose=True)
print(ica)
ica.plot_components(picks=range(0, ica.n_components_), ch_type=None, res=64, 
              cmap='jet', sensors=True, colorbar=True, title=raw_fil.filenames[0].split('/')[-1], show=True, outlines='head', contours=8, image_interp='cubic', inst=raw2)  
ica.plot_sources(raw2)
# can right click on component names to plot more information
# click on traces to reject components, and close window to save
ica.save(megfile.replace('.fif', '_bf01_40-ica.fif'), overwrite=True)
raw_fil.save(megfile.replace('speech_part2_sss.fif', 'task3_sss_bf01_40_ICAed.fif'), overwrite=True, verbose=True)
```
![image](https://github.com/user-attachments/assets/47b331a3-93b7-439b-84e5-9fcabfacc7f7)

You are now ready for sensor-space analysis.
# Preparing source space
If you have obtained a T1 structural scan of the subject, the first thing to do is to convert the dicom file using the recon-all command in your FreeSurfer (FS), which will automatically create a few subfolders in your designated MRI data folder. In the following command I ask the data to be organized into /sub24 in my default FS subject directory, in which case I had to manually set by the first command because I’m using a virtual Linux machine to run FS on my Windows computer like the following:

```
export SUBJECTS_DIR=/mnt/d/MEG_YS/fs_subjects
file=/mnt/d/MEG_YS/rawMRI/024/3531A593
recon-all -i $file -s sub24 -all
```

![image](https://github.com/user-attachments/assets/cf10d622-f08b-4c53-a84e-218281a190c9)

With the FS subject files, you can perform the following steps in MNE. It follows the MNE tutorial: https://mne.tools/dev/auto_tutorials/forward/30_forward.html#compute-forward-solution

1.	Make Boundary Element Model (BEM) surfaces. Note that this step needs FS installed on your computer. No need to worry if you use Mac or Linux, but if you run FS on a virtual system like me, you need to perform this in an MNE installed in the virtual system as well, not on Windows.
```python
mne.bem.make_watershed_bem(subject=subject,
    subjects_dir=subjects_dir,
    copy=True,
    overwrite=True,
    show=True,
)
mne.bem.make_scalp_surfaces(subject=subject,
    subjects_dir=subjects_dir,
    no_decimate=True,
    force=True,
    overwrite=True,
)
```
2.	Co-registration to align MEG and MRI coordinates. This and the following steps can be performed without FS. MNE provides a useful GUI for this purpose, which you can bring up with the following lines. The co-registration will result in a -trans.fif file, which you should save for later use.
```python
mne.gui.coregistration(inst=None,
    subject=subject,
    subjects_dir=subjects_dir,  # contains a sub-folder for subject
    head_high_res=True,
    # trans=None,  # only if you already have one
    interaction='terrain')
```
Here’s how the interface looks like when initialized. The first thing to do is to adjust the three fiducial points (simply select the fiducial name on the left panel then click at the point you want it to be on the head), then lock and save them.

![image](https://github.com/user-attachments/assets/e9c6c909-1142-449a-9826-888fefe0357e)

Next, under “Info source with digitization”, you can point to a file that has head digitization file in it—basically any raw file will do, I usually just use the raw recording prior to any preprocessing. Now you should see the digitization points and MEG helmet like below:

![image](https://github.com/user-attachments/assets/09baf163-36e2-4143-982a-e091fe8e69da)

To fit the points on the head, first click “Fit fiducials” on the right panel. This helps the later fit easier. Then click “Fit ICP”, which iteratively finds the best solution to fit digitization points to the head. Note that you can click on this multiple times for more iterations. You can also adjust the weights of different points at the bottom of the right panel, for example since nasion is a very obvious marker you can give it a higher weight.
If you are unsatisfied with the automatic fitting, you can also separately adjust x, y, and z coordinates by clicking the corresponding “Translation and Rotation” options. I find this usually takes a lot of time and the result don’t look much better than the automatic fitting. Therefore I mostly click “Fit ICP” a couple times until new iterations don’t make much changes anymore. I’m happy with the fit below:

![image](https://github.com/user-attachments/assets/44f42202-1d8c-469e-9da5-3909c8315d60)

Now you can save the transformation as *-trans.fif in your subject folder. Make sure to include the “.fif” extension when you type in the file name, MNE doesn’t do that automatically.

3.	Make a forward solution. You can save the resulting file as -fwd.fif. In most cases you won’t need this beyond preprocessing, but it’ll be needed if you want to apply beamforming method for source reconstruction.
```python
# fisrt make and save BEM solution
# conductivity = (0.3,)  # for single layer
conductivity = (0.3, 0.006, 0.3)  # for three layers
model = mne.make_bem_model(subject=subject, ico=4, conductivity=conductivity, subjects_dir=subjects_dir)
bem = mne.make_bem_solution(model)
# compute and visualize surface-based source space
src = mne.setup_source_space(subject, spacing="oct6", add_dist="patch", subjects_dir=subjects_dir)
# then make and save fwd solution using volume-based source space constrained inside skull
fwd = mne.make_forward_solution(raw_fname, trans=trans, src=src, bem=bem,  meg=True, eeg=False, mindist=1.0, n_jobs=-1, verbose=True)
```
4.	Compute the noise covariance matrix. In my experiment I use a 3-minute empty room (ER) recording prior to the experiment to compute the noise covariance. In this case you will first prepare the ER signal by following the same preprocessing procedure for the experimental data, i.e. mark the same channels as bad, SSS, bandpass filtering, and ICA using the -ica.fif you saved before. IMPORTANT: to ensure numerical stability, we constrain the rank of the covariance matrices (both noise and data) by the smaller of that computed from the ER or the data. This seems to be less of an issue if you are using inter-trial intervals to compute noise covariance. It’s also good to plot the noise covariance matrix to see if the shape (should be roughly diagonal) and the rank (should be around 70) make sense.
```python
rank_er = mne.compute_rank(er_ICAed, tol_kind="relative", tol=1e-3)
rank_raw = mne.compute_rank(raw, tol_kind="relative", tol=1e-3)
rk = np.min([rank_er['meg'], rank_raw['meg']])
rank = {'meg': rk}
noise_cov = mne.compute_raw_covariance(er_ICAed, tmin=0, tmax=None, rank=rank)
noise_cov.plot(er_ICAed.info, proj=True)
mne.write_cov(erfile.replace(fn, 'er_part2-cov_rk.fif'), noise_cov, overwrite=True, verbose=True)
```
5.	Finally, you can compute the inverse operator, which you need to save and use for source reconstruction later. Note the same constraint of rank by passing the rank parameter.
```python
inverse_operator = mne.minimum_norm.make_inverse_operator(raw.info, fwd, noise_cov, loose='auto', depth=0.8, rank=rank)
mne.minimum_norm.write_inverse_operator(trans.replace('speech_part1-trans.fif', 'speech_part2-oct-6-inv_rk.fif'), inverse_operator, overwrite=True)
```
# Additional sanity check
Before diving into sophisticated data analysis, it is good to first conduct a sanity check of the preprocessing outcome. For example, knowing that speech onset can evoke a strong response peak around 150ms in the auditory area gives us an idea what to expect in sensor as well as source space. If we don’t see such an onset response, there must be something wrong with the previous stages.

