A thorough description of the software is underway, but due to the complexity of the code it will take some time longer to properly describe. In the mean time, the LabVIEW files are uploaded and you can contact the authors directly if you have questions. 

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