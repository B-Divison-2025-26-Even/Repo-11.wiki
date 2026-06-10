Information Gathered for the Development of the Spice Sorter

| Sl. No. | Component Used   | Purpose and Working Principle   |
|---------|------------------|---------------------------------|
|    1    | Hopper (Funnel)  | Used to hold the mixed spices   |
|         |                  | and guide them onto the sorting |
|         |                  |  grid. The spices move downward |
|         |                  | naturally due to gravity. 
      |
|    2    | Vibrating Motor  | Creates vibrations that help    |
|         |                  | the spices spread evenly across |
|         |                  |  the sorting grid and prevent   |
|         |                  |  them from getting stuck. 
      |
|    3    | Sorting Grid     | Acts as the main sorting        |
|         |                  |  element. Spices smaller than   |
|         |                  | the hole size pass through the  |
|         |                  | grid, while larger spices remain|
|         |                  |   on the surface.               |
|         |                  |                                 |
|    4    | Servo Motor      | Provides controlled movement    |
|         |                  |   to operate the sweeper arm. 
  |
|    5    | Sweeper Arm      | Pushes the larger spices        |
|         |                  |  remaining on the sorting grid  |
|         |                  |   into a separate collection    |
|         |                  |   container.    
          |
|    6    | ESP32-WROOM-32   |                                 |
|         | Microcontroller  | Controls the overall operation  |
|         |                  | of the system, including the    |
|         |                  |vibrating motor and servo motor. |
|    7    | L298N Motor      |                                 |
|         |   Driver Module  | Acts as an interface between the|
|         |                  |  ESP32 and the vibrating motor, | 
|         |                  | supplying the required current  |
|         |                  | for motor operation.            |
|    8    | Collection       |                                 |
|         |    Containers    | Used to collect and store the   |
|         |                  | sorted spices after separation. |



 Working Principle of the Spice Sorter

The spice sorter is designed to separate mixed spices based on their size. The system combines a vibrating mechanism with a perforated sorting grid to achieve automatic sorting.

Initially, the mixed spices are poured into the hopper. The hopper directs the spices onto the sorting grid through gravitational flow. A vibrating motor attached to the system generates continuous vibrations, allowing the spices to spread uniformly over the grid surface and preventing blockages.

As the spices move across the grid, the smaller particles pass through the perforations and are collected in the first container. Larger particles, which cannot pass through the holes, remain on the grid surface.

Once the separation process is complete, the ESP32 microcontroller activates the servo motor. The servo rotates the sweeper arm, which pushes the larger spices into a second collection container.

In this way, the spices are automatically separated and collected according to their particle size without requiring manual sorting.



 Main Components Used

 Electronic Components
- ESP32-WROOM-32 Microcontroller
- L298N Motor Driver Module
- Servo Motor
- Vibrating Motor
- Power Supply

Mechanical Components

- Hopper 
- Sorting Grid 
- Sweeper Arm
- Collection Containers


 Sorting Method

 [Size-Based Mechanical Sorting]

The proposed spice sorter uses a simple size-based sorting technique. A perforated grid is used to distinguish between spices of different sizes. Smaller spice particles fall through the perforations, while larger particles remain on top of the grid. The vibrating motor improves the movement of spices and ensures smooth separation, while the servo-operated sweeper arm transfers the larger particles to a separate container.

This approach provides an economical, compact, and efficient solution for sorting spices in household kitchens and small-scale food processing applications.