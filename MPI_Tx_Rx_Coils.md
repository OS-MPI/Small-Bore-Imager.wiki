The combination of a transmit (also referred to as "drive" and "Tx") and receive ("Rx") coils form the basis of signal production and acquisition in MPI. Drive coils excite the SPIONs within the FOV with high amplitude AC magnetic fields (~12mT at 25kHz) and the receive coil acquires the signal while attenuating signal being generated directly from the drive coils.

<img src="Figures_For_Wiki/Electrical/3100_TxRx Assembly_V1cutaway.jpg">

***Figure 1:** A 3/4 rendering of the Tx/Rx assembly showing the coil arrangement and structural support.*

# Design overview
For the following coils, we have an overall free bore diameter of 50mm. This is to ensure a rat head can fit into our scanner.
## Drive Coils

To excite the particles within the FOV, there is a singular goal which is to create a drive field at sufficient amplitude. The word "sufficient" is intentionally left vague as the drive amplitude is heavily informed by the application. For instance, if you planning on modifying the small-bore imager for minimum power [such as Graeser et al. does for their system](https://www.nature.com/articles/s41467-019-09704-x.pdf?origin=ppub), a drive field of 6-8mT might be "sufficient"(1), but we use 12mT. The 12mT value comes from our particles (Vivotrax, Magnetic Insight, Alameda, CA) having their saturation value (and thus the point where substantial non-linearities come about) approximately 12mT. By driving higher amplitudes you gain SNR, but interestingly has been [shown to *lower* spatial resolution](https://aapm.onlinelibrary.wiley.com/doi/full/10.1118/1.4938097)(2). Further, if you build the MPS system, it is feasible to characterize the particles you plan to use and then optimize the excitation field amplitude based on those data.

The everpresent design limitation is heating. Heat is the name of the game with power electromagnet design. With high amplitudes, you get substantial thermal drift (especially without water cooling) and potentially coil damage if the heat really gets out of hand. Our current drive coil is passively air-cooled and seems to work well, but the thermal drift is definitely substantial, so adding water cooling is on the list of future improvements. Malhotra et al. describes an interesting method for water cooling [in their 2019 INSPECT paper](https://www.nature.com/articles/s41598-019-46882-6)(3). Keep in mind that other resistive elements in the drive current path with heat too. For our toroidal inductors in the Tx filter, we water cool them by wrapping water tubes around the inductors and flowing cold water. This is very easy to implement and has almost zero leaking risks. 

The most significant influence on the heating optimization question is wire diameter-- thin wire allows for higher turn density which means lower requisite current for a given magnetic field. *But* for a given current, heat density is proportional to diameter to the fourth power (Resistance is proportional to diameter squared, power is proportional to resistance squared), yet there is a geometric aspect to design to consider as well such as proximity effect and ensuring the coolant can sufficiently access the coils. 

With that said we have designed the following drive coil:



<img src="Figures_For_Wiki/Electrical/Tx_Layer1.PNG">

<img src="Figures_For_Wiki/Electrical/Tx_Layer2.PNG">


## Receive (Rx) Coil

The Rx coil in some ways has more subtle design decisions involved. Below is our design but keep in mind there are certainly options to explore. For one, wire diameter is a pretty major question for different (yet similar) reasons. There is the tradeoff of turns versus resistance again but this time the resistance plays a role because eventually, thermal noise can limit the sensitivity. One option we have discussed (and are testing on the MPS platform) is designing the coil so the coil thermal noise is equal to the pre-amp noise. 

<img src="Figures_For_Wiki/Electrical/Rx Coil.PNG">



#### Citations
     (1) Graeser et al. Human-sized magnetic particle imaging for brain application, 2019

     (2) Croft et al. Low drive field amplitude for improved image resolution in magnetic particle imaging, 2015

     (3) Malhotra et al. Tracking the Growth of Superparamagnetic Nanoparticles with an In-Situ Magnetic Particle Spectrometer (INSPECT)
