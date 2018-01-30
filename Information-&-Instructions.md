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
4. Init the display in by calling the init function `ECD.init();` 
5. Display whatever suits you with by using the update function with an array with bytes  `ECD.update(nextState[]);`

### Example Scetch
```
#include <rdot_ECSSR.h>
//latch_pin, clock_pin, data_pin, oe_pin, oxidation_time, reoxidation_time, reduction_time, number_of_registers);

rdot_ECSSR ECD(12, 13, 10, 11, 210, 30, 300, 2);

byte states[10] = {
 B1110111, //0
 B1000001, //1
 B1101110, //2
 B1101011, //3
 B1011001, //4
 B0111011, //5
 B0111111, //6
 B1100001, //7
 B1111111, //8
 B1111011 //9
};


void setup() {
  // put your setup code here, to run once:
  ECD.init();
  byte initState[2] = {B1111111, B1111111};
  ECD.update(initState); 
}

void loop() {
  // put your main code here, to run repeatedly:
  for(int s = 0; s<=6; s++){
    byte nextState[2] = {states[s], states[s+3]};
    ECD.update(nextState);
    delay(2000);
  }
}
```