#Machine part
yukkuri Cut have 2axis feeders(XY-table) , heater Cooling Fan.
![body](hardwareImg/body.jpg)
##feeders
X-feeder and Y-feeder is very same.just stacked.
![feeder](hardwareImg/feeder.jpg)
stepping motor , M5 long screw and liner slider is main parts.
* Stepping motor
![motor](hardwareImg/motor.jpg)
Simpliy just mounted, I made motor and M5 screw coupler from from M5 long nut.It's cheap way, not good for precision,but works anyway.
* Liner slider
I use liner sliders for drawer. It's cheap way.(Of cause not good for precision)
![linersider](hardwareImg/linerslider.jpg)

## heater
* heater arm
heater arm have position adjuster arm(small arm).It's important to keep vertical correctly.
![linersider](hardwareImg/heaterarm.jpg)

* heater hook
This hook made with brass wire.It's useful.you can hook wire quickly. 
![linersider](hardwareImg/heaterarm.jpg)

##Cooling fan
Cooling fan is important part.Any powerful cooling fan is OK.Acrylic consume much heat,but air consume very little heat.Because of this difference hot wire of air part 's temperature grows very high,and melt down.
Cooling fan reduce this difference.

#Electric circuit
YukkuriCut's Electric uses Arduino (32u4 CPU).I use arduino davinchi, arduino Leonard have good compatibility.
##parts
1. Arduino https://strawberry-linux.com/catalog/items?code=25005
2. MotorDriver(x2) https://www.switch-science.com/catalog/1742/
3. CurrentSensor https://www.switch-science.com/catalog/240/
4. Stepping motor(5V) http://akizukidenshi.com/catalog/g/gP-07600/
5. Heater driver FET  http://akizukidenshi.com/catalog/g/gI-08423/
6. 5V power supply (I recommend to use ATX power supply unit ) 


##connect parts to arduino
PIN numbers for arduino are written in config.h.Please see the file.

1. Motor drive : just connect as manual says(https://www.pololu.com/product/2134)
2. Current sensor: just connect as manual says.(https://www.pololu.com/product/1186) you have to add 1uF filter capacitor.
3. heater must connect as flowing
+5V ==> Nichrome wire (about 3cm) ==>current sensor  ==> (Drain)FET(Source) ==>GND
4. current sensor output:just connect as manual says
6. 4 Push switch  (Optional As XY-table move controller): Input pin ==>Push SW ==>GND


![Example connection](hardwareImg/connection.png)
