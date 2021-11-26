# Basic information
The display screen component (called Screenbuffer) reads data to display from the framebuffer in the backend. At the time of writing, only the MKRRGBMatrix and ArduinoGraphics libraries have been patched to work together with smce, but the frontend component has no dependencies to these libraries and more library patches can be added for other types of screens.  

## Important to note

Currently at the time of writing it is not possible to use both the camera and display screen component at once, since they are both hard coded to use the same framebuffer (resulting in weird behaviour if both are included at once).

## Usage

The MKRRGBMatrix class provides a MATRIX instance that can be used to call methods that affect the framebuffer. To enable the screen, _MATRIX.begin()_ must be called, and to turn off the screen _MATRIX.end()_ can be called. To start writing to the screen _MATRIX.beginDraw()_ must be called, and once it has been called the _MATRIX.set(x, y, r, g, b)_ can be used to set individual pixels to a certain RGB color. Nothing will be written to the framebuffer until _MATRIX.endDraw()_ is called, which will write it all at once for efficiency.

_MATRIX.set(x, y, r, g, b)_ arguments:  
x: x-coordinate of the pixel (0-11 for standard MKRRGBMatrix)  
y: y-coordinate of the pixel (0-6 for standard MKRRGBMatrix)  
r: saturation of red in RGB pixel color (0-255)  
g: saturation of green in RGB pixel color (0-255)  
b: saturation of blue in RGB pixel color (0-255)  

# Car Config File

_(vehicle_config.json)_  
```
{
     "from_scratch": true,
     "vehicle": "RayCar",
     "slots": {
         "Front": {
             "class": "AnalogRaycast",
             "name": "Front Infrared",
             "props": {
                 "pin": 0
             }
         },
         "FrontTop": {
             "class": "UltraSonic",
             "name": "Front UltraSonic",
             "props": {
                 "trigger_pin": 6,
                 "echo_pin": 7
             }
         },
         "Left": {
             "class": "AnalogRaycast",
             "name": "Left Infrared",
             "props": {
                 "pin": 1
             }
         },
         "Right": {
             "class": "AnalogRaycast",
             "name": "Right Infrared",
             "props": {
                 "pin": 2
             }
         },
         "Back": {
             "class": "AnalogRaycast",
             "name": "Back Infrared",
             "props": {
                 "pin": 3
             }
         },
         "Logo": {
             "class": "ScreenBuffer",
             "name": "DisplayScreen"
             }
         },
     "builtin": {
         "Left BrushedMotor": {
             "forward_pin": 12,
             "backward_pin": 14,
             "enable_pin": 13
         },
         "Right BrushedMotor": {
             "forward_pin": 25,
             "backward_pin": 26,
             "enable_pin": 27
         },
         "Gyroscope" : {
             "pin": 255
         },
         "Left Odometer": {
             "distance_pin": 35,
             "direction_pin": 34
         },
         "Right Odometer": {
             "distance_pin": 36,
             "direction_pin": 39
         }
     }
}
```

# Example of usage in sketch file
```
#include <ArduinoGraphics.h>  
#include <MKRRGBMatrix.h>

void setup() {  
	MATRIX.begin();  
	delay(1);  
}

void loop() {

	MATRIX.beginDraw();

	MATRIX.set(3, 6, 0, 0, 0);  
	MATRIX.set(8, 6, 0, 0, 0);

	//Eyes of smiley  
	MATRIX.set(3, 1, 255, 255, 0);  
	MATRIX.set(8, 1, 255, 255, 0);

	// Mouth of smiley  
	MATRIX.set(3, 4, 255, 255, 0);  
	MATRIX.set(4, 5, 255, 255, 0);  
	MATRIX.set(5, 5, 255, 255, 0);  
	MATRIX.set(6, 5, 255, 255, 0);  
	MATRIX.set(7, 5, 255, 255, 0);  
	MATRIX.set(8, 4, 255, 255, 0);

	MATRIX.endDraw();  
	delay(1000); 

	MATRIX.beginDraw();

	MATRIX.set(3, 4, 0, 0, 0);  
	MATRIX.set(8, 4, 0, 0, 0);

	//Eyes of smiley  
	MATRIX.set(3, 1, 255, 255, 0);  
	MATRIX.set(8, 1, 255, 255, 0);

	// Mouth of smiley  
	MATRIX.set(3, 6, 255, 255, 0);  
	MATRIX.set(4, 5, 255, 255, 0);  
	MATRIX.set(5, 5, 255, 255, 0);  
	MATRIX.set(6, 5, 255, 255, 0);  
	MATRIX.set(7, 5, 255, 255, 0);  
	MATRIX.set(8, 6, 255, 255, 0);

	MATRIX.endDraw();

	delay(1000);  
}
```