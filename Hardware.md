#parts
1. Arduino https://strawberry-linux.com/catalog/items?code=25005
2. MotorDriver(x2) https://www.switch-science.com/catalog/1742/
3. CurrentSensor https://www.switch-science.com/catalog/240/
4. Stepping motor(5V) http://akizukidenshi.com/catalog/g/gP-07600/
5. Heater driver FET  http://akizukidenshi.com/catalog/g/gI-08423/
6. 5V power supply (I recommend to use ATX power supply unit ) 
7. 12V power supply for small diameter nichrome wire (I recommend to use ATX power supply unit ) 
8. 92mm PC FAN (2.1W or higher power) for cooling nichrome wire
9. 3D printed parts from here http://www.thingiverse.com/thing:1823774
10. liner slider(x4) AP-1121C http://www.aiwametals.co.jp/syurui/mini.htm
11. MDF 300x450 T12 (for ground floor),300x300 T5.5 (for 1st floor),300x350 T9 (for 2nd floor)
12. Aluminum L angle 10x10 mm T1 (about 50mm length)
13. Brass wire φ1 (for wire tensioner )
14. Many M4 screw and few M3 screw
15. Nichrome wire Φ0.1~0.4
16. ATX power supply or 5V and 12V battery supply

#Machine part
yukkuri Cut have 2axis feeders(XY-table) , heater Cooling Fan.
![body](https://lh3.googleusercontent.com/NMwPP7gK9G-yU63h1-SKKCw3uyJk-VCY7qK1xs0Ibz0qLmNFv-IF4pxAEmMirCivX_mmc6gfy28=w2078-h1349-no)
##feeders
X-feeder and Y-feeder is very same.just stacked.
![feeder](https://lh3.googleusercontent.com/rwDzq6CRsuDoDr9fC7nRFXpfl-J5nfhTYJ9uOUhTUyWnw2u8iajrB0flnOzB7sinGCNSGe-T634=w2320-h1323-no)
stepping motor , M5 long screw and liner slider is main parts.
* Stepping motor
CfbfOsRLihlZ_rwYvqwmINChJGW_tQ2L0=w1290-h1280-no)
Simpliy just mounted, I use Φ6mm Vinyl tube as cupler .It's cheap way, not good for precision,but works anyway.
![motor](https://lh3.googleusercontent.com/JdiCr-NdioSr1t6YC3PpL8Og-R1s6OUqspXJTRDuP-

*nat holder
Nat for feeder screw must be zero backlash. I use double nat with spring.

Like this.
=======Nat |Spring |Nat holder | Nat =====

Following is nat holder for Lower stage.
![nat holder](https://lh3.googleusercontent.com/9nYZjogSLFTylC_-lghRKKgR5nvckAiI63CJPF4LoPyDPhO3y9O2OPRVjSwBA-CvaSC9S-ZwWo8=w1619-h1163-no)
Following is nat holder for Upper stage.
![nat holder](https://lh3.googleusercontent.com/FcBUixYJWPNoZTS4tHicWCh7T4F5E8TqhwFwYvF57Ms7EzDuT3-Ors1UaOQgziAbebflkV7k9_U=w1558-h1315-no)

* Linear slider
I use liner sliders for drawer. It's cheap way.(Of cause not good for precision)
AP-1121C http://www.aiwametals.co.jp/syurui/mini.htm

![linersider](https://lh3.googleusercontent.com/unCOxuiAiV8kn6ZV3swBtJqf8IdFZsYGRwZjXPl7uCCfnG3YwBikEIZR7mipwF_4jTN-izmntSg=w2246-h875-no)
I add 3D printed spacer.This height is 43.5mm It's good for 42mm stepping motor.

## heater
* heater arm
heater arm have position adjuster arm(small arm).It's important to keep vertical correctly.
Upper aluminum part adjust lateral tilt of nichrome wire,and lower  aluminum part adjusts longitudinal tilt.

![heater arm](https://lh3.googleusercontent.com/od4aJsqJjafyJHRMUrXw3f8YI4KYKvUOCGy2VzwmjC1rM9HQOBRDC3C2IBA75irnR7GqzAAq0jw=w1807-h1754-no)

You can make diamond shape hole with square file.
![how to make hole](https://lh3.googleusercontent.com/xXoDEr7NMV274zSOt5EsMl6gqZMqlBINMN9W6EFbqP-UfE8_VKfef1MAGwl9xZ2gn6tKT8lSm10=w2384-h1788-no)

* heater hook
This hook made with brass wire.Yarn(from left) is for tensioner.  It has been linked to weight.   
![heater hook](https://lh3.googleusercontent.com/PAAASFxbUgITC-Z5NrVbFyNUmG9WiLNeU3-ASg1cQmVAbYSe9YdFGS_spt6mlW-JQO9EvVu7D9c=w2214-h1688-no)

##Cooling fan
Cooling fan is important part.Any powerful cooling fan is OK.Acrylic consume much heat,but air consume very little heat.Because of this difference hot wire of air part 's temperature grows very high,and melt down.
Cooling fan reduce this difference. I use 92mm PC-FAN (power 2.1W)
![fan](https://lh3.googleusercontent.com/mgJiNhNMadLqUiiYCJw1hPsW6g_9y_3yfpntO9fLWO8Jge-nMKzWojUjBSyfdKCDtTDm9a8MIl0=w1847-h1779-no)


#Electric circuit
YukkuriCut's Electric uses Arduino (32u4 CPU).I use arduino davinchi, arduino Leonard have good compatibility.

##Example PCB board
Here is PCB board design (Please open with KiCAD)
https://drive.google.com/open?id=0B2MvWvAFndBdQzBrRlY2OEZTV3c

![PCB example](https://lh3.googleusercontent.com/z8WfgMWSolZsshR6Ip7KUEc7W8cnVUpTgHDkLygOorvFNsoHKhiYDkcPR9Z8wCko7gkB89WrA217Ao8BXjGchMgM5YfUvAJRF6_3zJcX72_8k-ea2u69ZsFiozZA_LaQy62R24MAorTfd4FDLz8YcUJNdz7WJ05UbM0WXGx78jQK6eE7u3N2Pjqa3_Z1MWww_bc1WVlu02eONydiAGXRAxqqpe_M6t2qPuoQUA2LgoftQ8BUPHyv_G7TTuOMyw5HVzFKTuZTyBmZrDTLP6zmHXD_3z9vVRrgdGUd5ZQRzuG2zwj4QCH1sYtaRvkoy0pPsiCOuy0AM7QvlKf5rL8fLniM1avlO5pPYL1aSgraIYW6SFUlyXuoUNgIBIUGDS88RU3ulo5Ar5dtBEXGcjbhH0S_dl9WAR3jSN0GAc5e9b5p640r1U68u6dmlmp8zK-xeZv8pOY70Fps13DX9KWl_EsdU_alSv1tkMpdruPZwhq8HTJQKzxLWWDsFcQEU8q7zl47HT9b-FTDj09lanR6A737s0mtUdLHSAlJiMc4w5J-Tx4UzFAfFOTQAKHz5c_woGfDSSuZMNsrpEGyqKpy4NlDyMUIjFPuE0wqU7OQE-gHanpACQ=w2482-h1862-no)

ATTENTION:
I use 5V for heater in this example design.But if you want to use Φ0.1mm nichrome wire.12V is need.
Just Connect 12V for heater instead of 5V.


##If you don't want to use PCB, connect parts to arduino yourself.
PIN numbers for arduino are written in config.h.Please see the file.

1. Motor drive : just connect as manual says(https://www.pololu.com/product/2134)
2. Current sensor: just connect as manual says.(https://www.pololu.com/product/1186) you have to add 1uF filter capacitor.
3. heater must connect as flowing
+5V ==> Nichrome wire (about 3cm) ==>current sensor  ==> (Drain)FET(Source) ==>GND
4. current sensor output:just connect as manual says
6. 4 Push switch  (Optional As XY-table move controller): Input pin ==>Push SW ==>GND


![Example connection](hardwareImg/connection.png)
