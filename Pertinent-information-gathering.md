[Information Collected from Various Sources for the Development of the Spice Sorter]

During the study of existing sorting mechanisms and automated material handling systems, several components and working principles were identified and incorporated into the proposed Spice Sorter design.

The hopper is used as the input section of the system. It stores the mixed spices and guides them onto the sorting platform using gravity. This ensures a continuous and controlled flow of material into the sorting mechanism.

A vibrating motor is employed to generate vibrations on the sorting platform. These vibrations help distribute the spices evenly across the sorting grid and prevent particles from accumulating at a single location. As a result, the sorting process becomes more efficient and consistent.

The core of the system is the sorting grid .The grid contains holes of a predetermined size, allowing smaller spice particles to pass through while retaining larger particles on the surface. This enables size-based separation without the need for complex sensors or image-processing techniques.

An ESP32 serves as the control unit of the system. It coordinates the operation of the vibrating motor and servo motor according to the programmed sequence.

A servo motor is used to provide precise rotational movement. It drives the sweeper arm, which is responsible for transferring the larger spice particles that remain on the sorting grid after the separation process.

The L298N motor acts as an interface between the ESP32 and the vibrating motor. It supplies the necessary current and enables the microcontroller to control motor operation effectively.

Finally, collection containers are placed beneath and beside the sorting grid to collect the separated spices. One container collects the smaller particles that pass through the grid, while the other receives the larger particles pushed by the sweeper arm.


[ Working Principle of the Spice Sorter ]

The spice sorter is designed to separate mixed spices based on their size. The system combines a vibrating mechanism with a perforated sorting grid to achieve automatic sorting.

Initially, the mixed spices are poured into the hopper. The hopper directs the spices onto the sorting grid through gravitational flow. A vibrating motor attached to the system generates continuous vibrations, allowing the spices to spread uniformly over the grid surface and preventing blockages.

As the spices move across the grid, the smaller particles pass through the perforations and are collected in the first container. Larger particles, which cannot pass through the holes, remain on the grid surface.

Once the separation process is complete, the ESP32 microcontroller activates the servo motor. The servo rotates the sweeper arm, which pushes the larger spices into a second collection container.

In this way, the spices are automatically separated and collected according to their particle size without requiring manual sorting.



 [ Main Components Used ]

 Electronic Components
- ESP32-WROOM-32 Microcontroller
- L298N Motor Driver Module
- Servo Motor
- Vibrating Motor
- Power Supply

[ Mechanical Components ] 

- Hopper 
- Sorting Grid 
- Sweeper Arm
- Collection Containers


[ Sorting Method ]

 (Size-Based Mechanical Sorting)

The proposed spice sorter uses a simple size-based sorting technique. A perforated grid is used to distinguish between spices of different sizes. Smaller spice particles fall through the perforations, while larger particles remain on top of the grid. The vibrating motor improves the movement of spices and ensures smooth separation, while the servo-operated sweeper arm transfers the larger particles to a separate container.

This approach provides an economical, compact, and efficient solution for sorting spices in household kitchens and small-scale food processing applications.