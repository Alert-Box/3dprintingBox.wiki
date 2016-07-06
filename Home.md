# How to make and assemble the box
This version is meant for 3D printing. The whole box will be 3D printed, and we'll explain the process on this page.

## What do i need to make this?
Before starting, let's review what we need to make this item.
* A 3D printer capable of at least 15*10cm on X/Y;
* Any rigid plastic that you like for the body;
* A rigid and clear plastic (natural PLA is good for this) for the diffusers/buttons;
* 3mm wood screws, in lengths of 12 and 16 mm;
* the electronics components as detailed in the electronics section;
* A raspberry pi.

# Print instructions
## First layer : front face
The first step is to print [the front panel](https://github.com/Alert-Box/3dprintingBox/blob/master/faceBox.stl). It is the part that holds the LCD, and also the front LED/buttons. It should be printed out of any rigid plastic that you like. By rigid, i mean something solid enough to screw in the holes meant for this. So anything but rubbery materials like ninjaflex will do. For the easiest print, go with PLA. If you intend to leave the box in your car, with sun, chose a more heat-resistant plastic such as ABS, or even better, tech-G.
Chose any infill you like, but it shouldn't change much, since the walls are thin. I would recommand against 0% infill, since it will make the screw slots more fragile. Again, high infill won't increase the print time much, since this is mostly flat parts.

### The LED diffusers
Now, we'll be printing [the LED diffusers](https://github.com/Alert-Box/3dprintingBox/blob/master/frontLedDiffuserButton.stl) that also serves as push-buttons.
Here, we'll be printing out of a clear enough plastic. Natural PLA is great in this case, but if you need heat resistance, go for nylons, tech-g, alloy910, etc.
This part is small, and we need 3 of those. Here, i would recommand full infill (100%) and the best quality. The full infill is to obtain an even diffusion in the part, and the high quality print is because those parts will show in the front.

### LED holders
Here, this part goes at the back of the diffusers, to hold the LEDs. As long as they are roughly the right size and shape, they'll do. So any plastic with any print quality will do here.

### LEDs/buttons bracket
Again, this part is purely functional, and is not seen from the outside. Print as you wish.

## Second Layer : the main electronics plate
Now it's time to print [the second layer of the box](https://github.com/Alert-Box/3dprintingBox/blob/master/faceBox_layer2.stl), that will house the Arduino.
This layer has similar constraints as the first one. However, only the walls will be seen from the outside. So top and bottom print quality doesn't matter much. Most of the print will be on the inside of the box, holding the electronics board. 

## Third Layer : the Raspberry pi compartment
The [third layer of the box](https://github.com/Alert-Box/3dprintingBox/blob/master/faceBoxLayer3.stl) is meant to hold the raspberry pi. If you decide to go without a raspberry pi, you can skip this layer, and print the corresponding backplate.
Same as the second layer, the walls will be seen from the outside of the print, but not much else.

## Back cover 
This is the last part of the box, the back cover. Depending on weather it will be viewable or not where you intend to place it, adjust the print settings accordingly to you expectations. It's mostly a Flat part, so not many differences from infill perspective here.

# Assembly of the box
Here, we'll go through the assembly, considering that you made the electronics properly, and will be using the 3D printed box. One general advice : do print layer after layer, and test if everything fits before printing the next layer. Indeed, if you need to adjust something, it will imply changes on subsequent layers, so it's wiser to print a layer, then assemble it's parts rather than print all parts at once.

## Front Plate
### General orientation
Take your front plate, and first of all, decide if you want the buttons on the right (classical right-handed configuration) or on the left (left-handed configuration). The box is reversible in that sense, so it's up to you. We won't go through the 2 configurations since it's the same, only with the part flipped.
So for right hand configuration, take your printed part, and have the front plate laying on your work surface. You should see the inside of the box, and the buttons will be **on your left**. Place the LCD in position, and the headers should be on the top right. If doing so, the buttons will be on the right when you face the device, and the text will be in the good orientation.

### Installing the LCD
Use 4 3*12mm wood screws to secure the LCD in place. If needs be, bend the headers slightly for an easy fit. One could also unsolder the headers and solder wires directly in their place.

### Installing the buttons
Next, to install the buttons, you have to make sure that the first button with the first LED (the one that is closest to the connector and the micro-controller) is on the top. It will make the line numbering and the LED numbering coherent, 0 being top, then 1 middle, and 2 bottom (with one extra for the LCD if it's 4 lines, with 3 as the last line). 
It's not a big deal if you wire it the other way, it only changes the numbering, and can be solved in software.

