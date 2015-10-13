Option #1	LED Cube 8x8x8

![block](http://i.imgur.com/yWFqRJU.gifv)

Instructables.com, 'LED Cube 8x8x8', 2015. [Online]. Available: http://www.instructables.com/id/Led-Cube-8x8x8/?ALLSTEPS. [Accessed: 29- Sep- 2015]. 
Instructables.com, 'How to build a 8x8x8 led cube (English version)', 2015. [Online]. Available: http://www.instructables.com/id/How-to-build-a-8x8x8-led-cube-English-version/?ALLSTEPS. [Accessed: 29- Sep- 2015].
Main Components need
LEDs
8x 74HC574 ICs (8 bit latch)
1x 74HC164
16x PN2222 transistors
1x 74HC138 IC
5v power supply

How does it work?
This LED cube has 512 LEDs. Obviously, having a dedicated IO port for each LED would be very impractical. Which means we would need a micro controller with 512 IO ports, and run 512 wires through the cube.
So, instead, LED cubes rely on an optical phenomenon called persistence of vision (POV).
If you flash a led really fast, the image will stay on your retina for a little while after the led turns off.
By flashing each layer of the cube one after another really fast, it gives the illusion of a 3d image, when in fact you are looking at a series of 2d images stacked onto one another. This is also called multiplexing.

With this setup, we only need 64 (for the anodes) + 8 (for each layer) IO ports to control the LED cube
The LED cube is made up of columns and layers. The cathode legs of every LED in a layer are soldered together. All the anode legs in one column are soldered together. 

Each of the 64 columns are connected to the controller board with a separate wire. Each column can be controlled individually. Each of the 8 layers also have a separate wire going to the controller board.

Each of the layers is connected to a transistor that enables the cube to turn on and off the flow of current through each layer.

By only turning on the transistor for one layer, current from the anode columns can only flow through that layer. The transistors for the other layers are off, and the image outputted on the 64 anode wires are only shown on the selected layer.

To display the next layer, simply turn off the transistor for the current layer, change the image on the 64 anode wires to the image for the next layer. Then turn on the transistor for the next layer. 

Load the on/off states of all the 64 LEDs

Load the data of the first latch onto the bus. Pull the CP pin of the first latch low then high. Load the data of the second latch onto the bus. Pull the CP pin of the second latch low then high. Load the data of the third latch onto the bus. Pull the CP pin of the third latch low then high. Rinse and repeat.

Pseudo-code

// PORT A = data bus
// PORT B = address bus (74HC138)
// char buffer [8] holds 64 bits of data for the latch array

PORTB = 0x00; // this pulls CP on latch 1 low.
for (i=0; i < 8; i++)
{

PORTA = buffer[i];
PORTB = i+1;

}

Why 74HC574?

They possess the high noise immunity and low power consumption of standard CMOS integrated circuits, as well as the ability to drive 15 LS-TTL loads. Due to the large output drive capability and the 3-STATE feature, these devices are ideally suited for interfacing with bus lines in a bus organized system.

The only problem with this setup is that we need 8 IO lines to control the CP line for each latch. The solution is to use a 74HC138. This IC has 3 input lines and 8 outputs. The input lines are used to control which of the 8 output lines that will be pulled low at any time. The rest will be high. Each out the outputs on the 74HC138 is connected to the CP pin on one of the latches.

Current draw with all LEDs on
 













74HC595 VS 74LS164
The 595 has a separate latch between the shift register and the output pins, while the 164 is only a shift register. That means that when you shift data into a 164, the outputs change for each clock pulse, and will momentarily have values that aren't aimed at that pin.  On a 595, you shift all 8 bits into the internal shift register, and then send a signal to the latch, which will transfer the bits to the output pins in parallel, with the output pins only getting the values that were sent to those pins.
 

Option #2 16*32 Dual-Color Dot Matrix Module Kit - Green + White
 
D. White, 'DIYTJ 16 x 32 Dual-Color Dot Matrix Module Kit - Green + White', DX.com, 2015. [Online]. Available: http://www.dx.com/p/diytj-16-x-32-dual-color-dot-matrix-module-kit-green-white-202393#.Vgi9d5eK_nI. [Accessed: 28- Sep- 2015].
Instructables.com, '32x16 LED Matrix Panel and Arduino', 2015. [Online]. Available: http://www.instructables.com/id/32x16-LED-Matrix-Panel-and-Arduino/?ALLSTEPS. [Accessed: 28- Sep- 2015].
Components need
1. SMD Capacitors (100nF)
2. 74HC138
3. APM4953
4. 74HC595
Dimensions
5.94 in x 2.95 in x 0.04 in (15.1 cm x 7.5 cm x 0.1 cm)
Weight
3.99 oz. (113 g)
Specification
16 x 32 color dot matrix uses the newest 8 x 8 color dot matrix module; F3.75/P4.75 transparent high brightness dot matrix; Column driver uses chipset 595; Row driver uses 138 + 4953 bus driver chipset 245.

