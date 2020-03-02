**The majority of this page describes a set of coils which are currently being manufactured, yet the published images were taken with a set of "diamond-shaped" shift coils described at the bottom of this page**


# Overview
The shift coils are a set of electromagnets that function to modulate the location of the FFL. This page covers the design process of these coils as well as the simulations which were used to come to that design. This page also describes some of the manufacturing concerns regarding the coils and associated components. 

## Primary Function
As the name implies, the function of the shift coils is to modulate the position of the FFL and form projections. To form projections the field produced by the shift coils must move the FFL by +/- FOV/2 to reach each edge of the field of view and include all of the particle information in the reconstruction. The frequency of the shift coils is directly coupled to imaging speed. For example, if you want to image at one image per five seconds, and have 64 projections in an image, you must shift at:
    64 projections/image * 1 image/5 seconds = 12.8 projections per second
    With two projections per period, this means the shift frequency is 6.4Hz

## Design
We opted for a "racetrack" style design with the new set of shift coils largely for the sake of manufacturability. The other concerns when designing the coils included field efficiency (how strong of a field can be produced per amp of current), amplifier matching, and thermal practicality. Field homogeneity, although certainly a consideration, is less important because slight inhomogeneities can be simply included in the reconstruction model. 
To maximize manufacturability as well as design flexibility we choose a design that is based on individual layers that are soldered together to form the full electromagnet.



### Electrical Design
Each coil consists of 12 layers of 20 turns each for a total of 240 turns and for these coils we are using 10 AWG solid core copper magnet wire. The layers are assembled in three sets of four layers as seen in the cross-section image below. We also explored the idea of having a single layer of thinner wire in direct contact with the heat sink to increase the efficiency of the system. Although it increased the efficiency (mT/Amp), it creates a significant hot spot in the coils as power density is proportional to Diameter^4 with constant current (derived below) and therefore didn't go with this idea to err on the side of caution. You can see simulations of both designs in the 'Thermal Simulation' section. 

<img src="Figures_For_Wiki/Electrical/1120_Shift Coil Assembly_V1.jpg">

### Thermal Design

In our experience, the system's duty cycle is limited by the shift coil heating. Given this, with the new coil design, we sought to maximize the heat dissipation by integrating heat sinks within the coils. We also have a thermally conductive Silicon Carbine compound between all layers to aide in the heat dissipation. We chose to use Rescor Castable Ceramics (Cat. No. 770, McMaster No. 8498K13, K=4.3W/(m*K)) for its relatively high thermal conductivity and electrical insulation properties. Yet this SiC compound resembles a coarse paste/cement and is quite to spread with less than 1 mm thickness, therefore, we included 1.5mm of this compound in the model to be safe. Another possible option is to use an electrically insulating potting epoxy (e.g. McMaster Part No. 7563A26, K=1.8W/(m*K)) doped with aluminum oxide or another thermally conductive, electrically resistive powder to increase the thermal conductivity. For example, when doped with 30% by volume of aluminum oxide, the effective thermal conductivity becomes ~3.3 W/(m*K), an 80% improvement (See the page on [thermal conductivity of a matrix](https://github.com/OS-MPI/OS-MPI-Main/wiki/Thermal-Conductivity-of-a-Matrix) for details)

#### Heat sinks
The heat sinks consist of a thin aluminum plate that sits between electromagnet layers and a thicker section containing a semi-circular groove that a copper tube is press-fit into. The thin section enables sufficient heat transfer while not creating unnecessary spacing between the windings and the center of the bore. On the top (surface farthest from the bore)a heat sink spans the surface and consists of three press-fit copper tubes. Both the internal heat sinks and the top heat sink cover only 1/4 of the shift coil's surface; this is because if they encompassed the full shift coil geometry, substantial eddy currents would flow through all these heat sinks and reduce the efficiency, especially at higher temporal resolutions. 

##  Simulations
The following simulations were done in FEMM 4.2, a 2D electromagnetic and thermal simulation software package. It is free to use, relatively simple, and has reference tutorials. The files we used for these simulations are included with this GitHub page (.FEM files for magnetics, and .FEH for thermal).

### Electromagnetic Simulation
![Figure 1](Figures_For_Wiki/Simulations/Electrical/Magnet_Cross_Section_ExplicitLayers_Minus14AWG.PNG)
![Figure 2...update](Figures_For_Wiki/Simulations/Electrical/Magnet_Cross_Section_ExplicitLayers_Plus14AWG.PNG)

Figures 1a-c, and 2a-c show the results of the simulations where Fig. 1 is the case that only 10AWG wire, and Fig. 2 shows the field if there is an additional layer of 37 turns of 1.5mm (~14AWG) wire. The field efficiency with the extra layer was 1.17mT/Amp and 0.99mT/Amp without. Therefore adding the extra layer leads to ~18% greater efficiency. Despite us opting to not use this for heating concerns, if you are amplifier power limited, this might be a practical approach. 

### Thermal Simulation
For the thermal simulations, we assumed isolated boundaries on all external faces besides those with water coolant. On the water coolant faces, we assumed a fixed temperature (5 deg. C, although variation in this will only cause a scalar temperature shift for the whole coils). 

## Construction

To construct the magnets we took different approaches for the old "Diamond-shaped" coils and the new "racetrack-shaped" ones. Despite different geometries, they both share a common design feature, which is they have a flat section of the profile. We learned this is can complicate manufacturing it a surprising amount because the wire tends to "bow" out on these flat sections-- there is further discussion on this matter in our page on the magnet winding jig, though. The major difference between them (besides shape, wire geometry, turn count and coolant scheme...) is in their manner of assembly. The diamond coils were made in a single shot and were wound of a single length of wire that was encased in thermally conductive epoxy as we went. The first layers went well but eventually, entropy kicks in and a certain amount of disorder is inevitable especially in those bowed out flat sections. This imperfection results in diminished heat transfer. The other consideration is if for whatever reason there is an issue with a coil we would need to rewind the entire magnet. To overcome this, for the newer "racetrack" coils we wind each layer individually on our in-house made magnet winding jig. The advantages are that there is *far* more control with regards to neatness, if there are errors you can simply disregard a single layer, if you replace the amplifier it is easy to add or take away turns to impedance match, and overall it gives more control to the user.




## Diamond Coils

<img src="Figures_For_Wiki/Electrical/DiamondSelectionCoils_Top.png">

As we have mentioned a few times, the coils currently on our system are shaped somewhat like diamonds. This shape comes from balancing the goal of having a Helmholz pair arrangement of coils but simultaneously needing to have the coils extend past the ends of the permanent magnets. The shape satisfied those criteria quite well and the field efficiency is good, but the most significant flaw in the design came from over-estimating the effective thermal conductivity of the coils due to the difficulty in winding it in an ideal pattern. The other oversights which we have since learned from are ensuring there are dielectric breaks within *all* metallic loops if possible. Copper is great for its thermal conductivity, but the eddy current loops caused by the electrical conductivity serve only to diminish the efficiency of the magnet.




