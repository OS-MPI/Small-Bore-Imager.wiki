# Overall Imager Electrical Design
This page provides a broad overview of the electrical systems focusing on the theory and only provides essential details within each of the linked pages are more explicit descriptions of composition and assembly. For example, this page describes the gross function, design theory, winding count, and configuration for the drive coil, but the page covering this coil explains the way it was manufactured, simulations, future improvements, etc. 
## Overview
The electrical systems of this imager are categorized into three discrete section: the "Drive" or "Transmit (Tx)" system which produces the high frequency (~25kHz) magnetic field which excites the SPIONs, the "Receive (Rx)" system which as the name implies receives the signal from the particles and amplifies and filters it, and finally the "Shift" coils which produce low frequency (~10 Hz) magnetic fields that work with the FFL magnets and the gantry's motion to modulate the FFL location and produce projections.

## Transmit System
### [Drive Coil](MPI_Tx_Rx_Coils)
#### Primary function
The function of the drive coil is to create an AC magnetic field at 25kHz with an amplitude of +/- 12mT (24mT Pk-Pk), which magnetizes the SPIONs within the FFL and thus produces the signal used for image reconstruction. 
#### Construction
The drive coil is a two-layer, passively cooled, solenoid coil constructed of _ turns of _x__mm Litz wire. The drive coil is wholly encased in epoxy to stabilize the wires during operation. The coil former and frame of the drive coil holder are constructed from 3D print material (ABS). The drive coil holder is designed to enable natural convection to flow fairly uninhibited. 
### Transmit Filter
#### Primary filter function
The purpose of the filter is to minimize the impedance of the drive frequency and simultaneously maximize the harmonic attenuation. Therefore, we currently use a tuned low-pass filter which has a resonance at 25kHz and ___ attenuation by the third harmonic at 75kHz.
Another goal of the filter is to ensure stability of the system, and to accommodate this goal all of the toroidal inductors are water cooled and the capacitors are Celem power capacitors (__Details__). All steel components have been removed from the Tx chain including threaded inserts which originally came in the power capacitors to mitigate the risk of non-linearities being introduced within the high-power transmission. The filter is enclosed within a shielding box constructed out of aluminum. The shielding is largely to keep the high-power 25kHz signal from radiating into the receive chain. 

## Receive System
### [Receive (Rx) Coil](MPI_Tx_Rx_Coils)
#### Primary function
The primary function of the Rx coil is to maximize the signal acquired from the particles while simultaneously inhibiting the magnetic field from the Tx coil from inducing a signal. To accomplish this we employ a "gradiometer" design which consists of two oppositely wound coils wired in series. In the case of an AC homogeneous (such as an ideal Tx coil) field the voltage induced in one coil will equally and oppositely be induced in the other and creating net-zero signal. On the other hand if there are particles making the field inhomogeneous, the differential field causes unequal voltages and a net signal proportional to the particles.
#### Construction
The Rx coil is wound from ____ Litz wire which is epoxied inside the Tx coil. The epoxy serves two purposes: first it strongly couples any motion in the Tx coil and the Rx coil which prevents vibrations from inducing signal stemming from differential motion, and similarly it disallows the wires from moving relative to each other (perhaps from heating). Like the Tx coils, the Rx coil is two layers and wound on a 3D printed former. 
### Receive Filter
#### Primary Purpose
The singular goal of the Rx filter is to maximize the signal-to-noise ratio (SNR) by attenuating frequencies not used in the reconstruction where possible. 
#### Filter design
The Rx filter is a component which is currently under debate. Either it can be designed to resonate at F3 to improve the sensitivity of the system, although this approach has a risk for reducing spatially relevant information. The other approach more often used within the field of MPI is to use a broadband receive chain and a notch filter to reduce drive feedthrough. A third option is to receive broadband without notching out the drive frequency, and attenuating it purely by geometric decoupling ('Geometric decoupling' refers to the gradiometer cancelling out the homogeneous field at the drive frequency.) with active cancellation further attenuating drive coil feed-through. We currently use a filter which is resonant at the third harmonic. 

### Low Noise Amplifier
We are currently using two pre-amplifiers in series, first the ______ directly fed into the Stanford Research System SR 560. This arrangement had greater noise performance than either system individually with equivalent gains. 
