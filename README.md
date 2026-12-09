# Hackpad
This is a custom Hackpad I made for Hack Club's Fabricate, complete with 7 keys, a rotary encoder, and a 0.91-inch OLED.

It was my first time experimenting with KiCad and firmware design, so it took me a while to get the hang of things. But I'm proud to
say that, after about 10-ish hours of work, I have my own original design to share and put to use at home.

Each of the 7 keys has a different function, mainly easy shortcuts that I might reprogram later depending on my needs:

COPY&nbsp;&nbsp;&emsp;PASTE&emsp;&nbsp;&nbsp;UP&emsp;&emsp;&emsp;&nbsp;MUTE\
CUT&emsp;&emsp;LEFT&emsp;&emsp;&nbsp;DOWN&emsp;&nbsp;&nbsp;RIGHT

Pressing the rotary encoder mutes/unmutes, and rotating it adjusts the volume.

I coded firmware to make a Bongo Cat on the OLED screen hit faster and faster as global WPM (tracked by a background Python program) increases.

# CAD Model
Made in Fusion, with an upper and lower half. Complete with a USB hole and a slanted bottom to allow for an easier key-pressing angle.
<img width="1033" height="697" alt="image" src="https://github.com/user-attachments/assets/e372f754-b8ed-4acb-870a-47b4e3817ec1" />

# Schematic and PCB
I used a 2x4 matrix to wire my switches and rotary encoder (which is on COL 3, ROW 0).\
Schematic:\
<img width="765" height="312" alt="image" src="https://github.com/user-attachments/assets/0e8e8c3c-4d0e-4c48-8a00-793225246908" />

PCB:\
<img width="823" height="617" alt="image" src="https://github.com/user-attachments/assets/19ad10df-f037-4328-a3eb-4484f645048a" />

# Bill of Materials
**See BOM.csv for the list of prices and links**
- 1x Seeed XIAO RP2040
- 7x Cherry MX key switches
- 5x M3x16mm screws
- 5x M3x5mx4mm heatset inserts
- 1x EC11E rotary encoder
- 1x 0.91-inch OLED display
- 7x White DSA keycaps
