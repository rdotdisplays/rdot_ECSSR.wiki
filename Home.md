# rdot display - an ultra energy efficient electronic paper 

ECSSR Features: 
* Bendable
* 120um Thinn
* Reflective
* Very Low Cost
* Energy Efficient

_On this page you'll find drivers and guidelines to start using the rdot display._

## Display Versions
* ECSSR
* ECS

## Using the library with rdot displays
1. Download the rdot_ECSSR library and put in your "projects/libraries" folder. 
2. Include the library in your Arduino sketch:
`#include <rdot_ECSSR.h>`
3. Create an instance of the rdot_ECSSR class
`rdot_ECSSR ECD(int latch_pin, int clock_pin, int data_pin, int oe_pin, int brightify_time, int rebrightify_time, int darkyfy_time, int number_of_registers);` 


### Example Scetch
`#include <rdot_ECSSR.h>` 