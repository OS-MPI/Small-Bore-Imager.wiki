_**A thorough description of the software is underway, but due to the complexity of the code, it will take some time longer to properly describe. In the meantime, the [LabVIEW files are uploaded](https://github.com/OS-MPI/Small-Bore-Imager/tree/master/Software) and you can contact the authors directly if you have questions.**_ 
_____
_____


* _**Bed_control.vi:**_ MainVI for moving bed, keeping track of bed position etc.
* _**MPI2_continious_implementation.vi:**_ Main GUI, all modes of operation are based in this VI
* _**baseline_update.vi:**_ Sub-VI used in the Swinging imaging mode only
* _**bed_position.txt:**_ File used for the tracking of the current bed position
* _**cluster_append.vi:**_ Sub-VI for appending new image dataset to cluster
* _**determine_fourier_component.vi:**_ Sub-VI doing the actual primary data analysis (FFT, pick 3rd harmonic)

* _**Encoder:**_ 
     * _**absolute_position.vi:**_ Convert relative position to absolute position for gantry rotation (encoder turns multiple times per 1 gantry rotation)
     * _**rotary_encoder_lookup.vi:**_ Lookup-Table for Rotary encoder
* _**global_variables.vi:**_ 
* _**hdf_helpers:**_ All HDF-Saving-stuff
     * _**ComputerName.vi:**_ Determines ComputerName (get’s stored in the HDF)
     * _**file_path.vi:**_ Creates file names with date&time stamps for HDF & TDMS (raw data)
     * _**read_bed_position.vi:**_ Reads bed position from bed_position.txt
     * _**save_image.vi:**_ Stores the Live recon image such that we can view it in HDFView
     * _**save_mpi_hdf.vi:**_ Sub-VI saving a cluster to an HDF
     * _**save_spectroscopy_hdf.vi:**_ Like save_mpi_hdf.vi but for spectroscopy data

* _**Online_recon:**_
     * _**LPF.m:**_ Lowpass filter, used within iradon_recon.m
     * _**iradon_recon.m:**_ Matlab recon script
     * _**reshape_projs.m:**_ Format the data appropriately for iradon_recon.m
     * _**run_recon.vi:**_ SubVI containing the Matlab calls and the recon GUI

* _**resort_sinogram_data.vi:**_ Sub-VI taking care of re-sorting the sinogram for shifting up & down
* _**rotation_control.vi:**_ Sub-VI controlling the rotation of the gantry
* _**save_and_process_continious_image_data.vi:**_ SubVI with the consumer taking care of new images (sending them to saving & recon asynchronously)
* _**transmit_receive.vi:**_ Sub-VI taking care of the DAQ

* _**waveform_generation:**_ 
     * _**cut_first_points.vi:**_ Remove first n points from a waveform such that waveform is delayed or "advanced" by dt given as input parameter
     * _**delete_waveform_points.vi:**_ Remove [length] pts from waveform at specified position
     * _**ensure_last_waveform_point_0.vi:**_ Hardcode last waveform point to 0
     * _**gen_digital_blank.vi:**_ Motor waveform
     * _**gen_digital_on_off.vi:**_ Motor Waveform
     * _**gen_drive_waveform.vi:**_ 25 kHz generation
     * _**gen_pulse_train.vi:**_ Motor clock waveform
     * _**gen_shift_curr_pattern.vi:**_ Shift current waveform generation
     * _**gen_sine_shift.vi:**_ Shift current waveform generation 2
     * _**patch_add.vi:**_ Add patch imaging modulation
     * _**repeat_waveform.vi:**_ Repeat a given waveform sample n times (basically concatenate waveform with itself n times)
