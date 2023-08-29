<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_01.png" width=70% height=70%>

## The PU-7 mainboards can be found in:

* Japanese release consoles SCPH-1000 and SCPH-3000

### You have to disassemble the Playstation 1 completely to get to the mainboard. PLEASE REMOVE ALL CABLES FROM THE POWER SUPPLY. MAKE SURE THAT THE POWER CORD IS DISCONNECTED!
## 1. Search for a 100 pin IC is labeled CXD2516Q. You will find it in the upper left corner. See picture below

<a href="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_01.png" target="_blank">[Hello, world!](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_01.png)</a>

<a href="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_01.png">
 <img src="[dein bild](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_01.png)">
</a>

[<img src="http://www.google.com.au/images/nav_logo7.png">](http://google.com.au/)

### (Remember the purple area as well. We will get to it later in this guide. For now we'll focus on the red area.)

## 2. Find the chip labeled CXD2516Q as shown in the picture. Please make sure it has this name on it, otherwise this guide does not apply. It needs to have the following pins lifted:
11, 14, 18 and 72. 
Please make sure that only the shown pins are lifted.

![2](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_02.png)

## 3. Please be careful not to damage the mainboard when lifting pins. Use a needle or x-acto knife and a fine soldering tip to simply touch the pin and apply some heat, then gently lift it from underneath using the needle or blade.

![3](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_03.png)

## 4. Please make sure that you have lifted the pins completely. They should not have contact with the motherboard, nor with each other.

![4](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_04.png)

## 5. Now we'll get to the purple area on the mainboard top side. In this area you can see the 67mhz oscillator. You need to desolder/remove the small resistor and the filter. They are marked in the picture below.

![5](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_05.png)

### We are now finished with the top side of the mainboard; turn it bottom side up. Here, 3 resistors have to be desoldered and then the Quick Solder Board (QSB) installed.

![6](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_06.png)

## 6. First we need to desolder the 3 resistors as shown

![7](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_07.png)

## 7. Place the QSB on the mainboard as shown, the yellow markings help with the alignment. 

![8](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_08.png)

## 8. Connect the APLL (violet) and LIDSW (yellow) pad from the QSB to the marked location. Please ensure that the cable does not run over the metal areas where the shield could crush it.

![9](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_09.png)

### It should look like this:

![10](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_10.png)

![11](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_11.png)

## 9. The difficult part is now finished, but the lower part of the console shell still needs to be prepared. Clip off the small plastic pin marked below in red. This is necessary to prevent the flex cable from pinching and taking damage during installation.

![12](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_12.png)

## 10. Connect the flex cable to the cable holder on the QSB (blue side up) and close the cable holder.

![13](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_13.png)

## 11. When this is done you can lead the flex cable to the top side. Attaching a single layer adhesive tape to the flex at the edge is recommended. 

![14](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_14.png)

Next you can fold the flex like this. Make sure that the cable does not slip out of place. Route the flex cable through the hole and carefully apply back the top shield.

These steps are necessary to prevent the flex cable from pinching and taking damage during installation.

[PICTURE HERE]

## 12. Prepare the PCB and push all 3 spacers into the xStation board. If you look at it from above they can be found in:
### - the lower middle (right next to the ESP32)
### - the upper right corner
### - the upper left corner.
**(The spacers are a bit too long for installation in a PU-7. We recommend that you shorten them a bit, so that the xStation pcb rests securely.)**

![15](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_15.png)

## 13. Now grab the other side from the flex cable and carefully connect it to the cable holder on the xStation. When it is done you have to fold the flexcable a bit. Folding it like this is best:

![16](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_16.png)

## 14. Mount the xStation on the posts of the original Disc Drive. It should look like this:

![17](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_17.png)

### When everything is ready, you have to reassemble the Playstation 1 in reverse order.

## A freshly installed xStation: 

![18](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_18.png)

### You may want to secure the xStation using the old rubber feet, or install a 3D printed SD card mount
* https://github.com/x-station/xstation-releases/wiki/using-rubber-feet-to-secure-the-xStation,-optional-sd-card-extender

### If you want to use an SD card extender, please check this important information
* https://github.com/x-station/xstation-releases/wiki/important-installation-information-for-3D-printed-SD-card-mount