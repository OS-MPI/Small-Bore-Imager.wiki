# How far apart should the permanent magnets be?
This question is fundamental to the rest of the design and is on the docket for first questions to be asked. The reason it is fundamental is that it plays a profound role in nearly every other component essential to MPI. Within this page, a select group of intertwined design parameters will be discussed. It is a pretty good bet that you, the reader, are not this far in the Wiki because you are trying to build a 1:1 copy of our system (but feel free to!), more likely you have a specific application in mind and would like to optimize the design for purpose. The magnet location is a great place to start.

## Resolution
If you move the magnets closer together you get higher resolution images because the gradient goes up but as the gradient increases, if the field of view is maintained, this gradient increase puts a similar on the shift coils. So if the gradient is doubled, the FWHM of the FFL is halved, which doubles the resolution, and doubles the amount of field (and thus current) the shift coils need to supply-- and power goes with current squared. 

## Bore Diameter
If you move the magnets closer together, the copper bore needs to shrink a proportional amount. For small changes this is probably fine and besides the heating effects on the shift coils likely wont have a major impact. But as the bore gets substantially smaller, unless you reduce the drive coils too (which reduces the Rx coils) you will start to have a greater proximity effect of the tube on your drive coils, lowering the efficiency of those coils requiring more power increasing heating problems etc. 

## Permanent Magnet Edge Effects
The length-to-spacing ratio of the permanent magnets should be kept approximately the same due to edge effects of the FFL, so if you reduce the diameter of the bore and bring the PMs closer together, you can also get away with shorter PMs to a degree, and therefore shorten the shift coils. 