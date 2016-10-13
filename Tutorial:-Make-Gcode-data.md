#about
This tutorial is a example of making gcode file for YukkuriCut.

flowing is the goal of this tutorial
![tutorial goal](tutorialImg/result.jpg)


#Installs
* Inkscape
https://inkscape.org/
* Gcode tool
http://www.cnc-club.ru/forum/viewtopic.php?t=35#p140

#Make gcode with Inkscape 
step1  
![step1](tutorialImg/q1.jpg)
step2  
![step2](tutorialImg/q2.jpg)
step3  
![step3](tutorialImg/q3.jpg)
step4  
![step4](tutorialImg/q4.jpg)
step5  
![step5](tutorialImg/q5.jpg)
step6  
![step6](tutorialImg/q6.jpg)
step7  
![step7](tutorialImg/q7.jpg)
step8  
![step8](tutorialImg/q8.jpg)
step9  
![step9](tutorialImg/q9.jpg)
step10  
![step10](tutorialImg/q10.jpg)
step11  
![step11](tutorialImg/q11.jpg)
step12  
![step12](tutorialImg/q12.jpg)
step13  
![step13](tutorialImg/q13.jpg)
step14  
![step14](tutorialImg/q14.jpg)
step15  
![step15](tutorialImg/q15.jpg)
step16  
![step16](tutorialImg/q16.jpg)
step17  
![step17](tutorialImg/q17.jpg)
step18  
![step18](tutorialImg/q18.jpg)
step19  
![step19](tutorialImg/q19.jpg)
step20  
![step20](tutorialImg/q20.jpg)
step21  
![step21](tutorialImg/q21.jpg)

#Edit header and footer of gcode
##1st: convert gcode
too/ngcfilter.py is gcode converter for yukkuricut 
```bash
python  ngcfilter.py  < some_output_form_inkscape_gcodetool > result.ngc
```
##2nd:edit header
you have to set feed rate,heater current.
Default speed and heater current is for dry run.(for check table moving)
```gcode
G90          set absolution position mode
G01 F2.4    set feed rate 2.4mm/sec []
M104 S0.1    set heater current 1.5A
```
Heater current and feed rate  mainly depend on nichrome wire diameter.
0.1mm/sec and 1.0A is typical for Φ0.2mm nichrome wire.  

#Let's cut
now you have the gcode!
Any gcode sender can send the gcode (may be).

if you have python on Mac.you can use my simple tool (putg.py).
```bash
python putg.py   < youregcode.ngc
```
putg.py use /dev/cu.usb*. So only ONE USB serial (i.e. yukkuricut) device is connected. 