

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
PIN numbers were written in config.h.Please see the file.
1. Motor drive : just connect as manual says
2. Current sensor: just connect as manual says. you have to add 1uF filter capacitor.
3. heater must connect as flowing
+5V ==> Nichrome wire (about 3cm) ==>current sensor  ==> (Drain)FET(Source) ==>GND
4. current sensor output:just connect as manual says
6. 4 Push switch  (Optional As XY-table move controller): Input pin ==>Push SW ==>GND
 
