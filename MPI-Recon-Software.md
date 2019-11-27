A thorough description of the software is underway, but due to the complexity of the code it will take some time longer to properly describe. In the mean time, here is a list of the individual LabVIEW VIs which are used and a brief summary of what they do. The LabVIEW files are uploaded and you can contact the authors directly if you have questions. 

_____
____
* _**Bed_control.vi:**_ MainVI for moving bed, keeping track of bed position etc.
* _**MPI2_continious_implementation.vi:**_ Main VI for operating imager
* _**baseline_update.vi:**_ Sub-VI used in the Swinging Imaging mode only
* _**bed_position.txt:**_ File used for tracking current bed position
* _**cluster_append.vi:**_ Sub-VI for appending new image dataset to cluster
* _**determine_fourier_component.vi:**_ SubVI doing the actual data analysis (FFT, pick 3rd harmonic)

* _**Encoder**_
     * _**absolute_position.vi:**_ Convert relative position to absolute position for gantry rotation (encoder turned multiple times per 1 gantry rotation)
     * _**rotary_encoder_lookup.vi:**_ Lookup-Table for Rotary encoder
* _**global_variables.vi:**_ Sub-VI containing the global variables (DAQ-Channels, Parameters for Fourier, etc.)
* _**HDF_Helpers**_
     * _**ComputerName.vi:**_ Determines computer name, which gets stored in HDF
     * _**file_path.vi:**_ Creates file names with date&time stamps for HDF & TDMS (raw data)
     * _**read_bed_position.vi:**_ Reads bed position from bed_position.txt
     * _**save_image.vi:**_ Stores the Live recon image such that we can view it in HDFView
     * _**save_mpi_hdf.vi:**_ SubVI saving a cluster to an HDF
     * _**save_spectroscopy_hdf.vi:**_ Like save_mpi_hdf.vi but for spectroscopy data
* _**online_recon**_
     * _**LPF.m**_ Lowpass filter, used within iradon_recon.m
     * _**iradon_recon.m**_ Matlab recon script
     * _**reshape_projs.m**_ Format the data appropriately for iradon_recon.m
     * _**run_recon.vi**_  SubVI containing the Matlab calls and the recon GUI
**VIs employing our power distribution unit(PDU) and the binaries needed are currently not posted as we verify that we are allowed to distribute the files. Please contact us with questions about the PDU if you are looking to implement it.**

* _**resort_sinogram_data.vi:**_ Sub-VI taking care of re-sorting the sinogram for shifting up & down
* _**.vi:**_ 
* _**.vi:**_ 
* _**.vi:**_ 
* _**.vi:**_ 
* _**.vi:**_ 


