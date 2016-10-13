#Machine part
yukkuri Cut have 2axis feeders(XY-table) , heater Cooling Fan.
![body](https://lh3.googleusercontent.com/NMwPP7gK9G-yU63h1-SKKCw3uyJk-VCY7qK1xs0Ibz0qLmNFv-IF4pxAEmMirCivX_mmc6gfy28=w2078-h1349-no)

##feeders
X-feeder and Y-feeder is very same.just stacked.
![feeder](https://lh3.googleusercontent.com/rwDzq6CRsuDoDr9fC7nRFXpfl-J5nfhTYJ9uOUhTUyWnw2u8iajrB0flnOzB7sinGCNSGe-T634=w2320-h1323-no)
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

##Example PCB board
Here is PCB board design (Please open with KiCAD)
https://drive.google.com/open?id=0B2MvWvAFndBdQzBrRlY2OEZTV3c

![PCB example](https://lh3.googleusercontent.com/z8WfgMWSolZsshR6Ip7KUEc7W8cnVUpTgHDkLygOorvFNsoHKhiYDkcPR9Z8wCko7gkB89WrA217Ao8BXjGchMgM5YfUvAJRF6_3zJcX72_8k-ea2u69ZsFiozZA_LaQy62R24MAorTfd4FDLz8YcUJNdz7WJ05UbM0WXGx78jQK6eE7u3N2Pjqa3_Z1MWww_bc1WVlu02eONydiAGXRAxqqpe_M6t2qPuoQUA2LgoftQ8BUPHyv_G7TTuOMyw5HVzFKTuZTyBmZrDTLP6zmHXD_3z9vVRrgdGUd5ZQRzuG2zwj4QCH1sYtaRvkoy0pPsiCOuy0AM7QvlKf5rL8fLniM1avlO5pPYL1aSgraIYW6SFUlyXuoUNgIBIUGDS88RU3ulo5Ar5dtBEXGcjbhH0S_dl9WAR3jSN0GAc5e9b5p640r1U68u6dmlmp8zK-xeZv8pOY70Fps13DX9KWl_EsdU_alSv1tkMpdruPZwhq8HTJQKzxLWWDsFcQEU8q7zl47HT9b-FTDj09lanR6A737s0mtUdLHSAlJiMc4w5J-Tx4UzFAfFOTQAKHz5c_woGfDSSuZMNsrpEGyqKpy4NlDyMUIjFPuE0wqU7OQE-gHanpACQ=w2482-h1862-no)

##If you don't want to use PCB, connect parts to arduino yourself.
PIN numbers for arduino are written in config.h.Please see the file.

1. Motor drive : just connect as manual says(https://www.pololu.com/product/2134)
2. Current sensor: just connect as manual says.(https://www.pololu.com/product/1186) you have to add 1uF filter capacitor.
3. heater must connect as flowing
+5V ==> Nichrome wire (about 3cm) ==>current sensor  ==> (Drain)FET(Source) ==>GND
4. current sensor output:just connect as manual says
6. 4 Push switch  (Optional As XY-table move controller): Input pin ==>Push SW ==>GND


![Example connection](hardwareImg/connection.png)
