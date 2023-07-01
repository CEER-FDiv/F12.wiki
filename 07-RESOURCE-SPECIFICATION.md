## 7.1 Mass calculation
 #### Acrylic Sheet mass of vehicle
      Dimensions =23cm*12.7cm*12cm
      Volume     =3505.2 cm^3
      Mass       =3505.2*1.15
                 =4030.98 gms= 4.030 kg

 #### Acrylic Sheet mass of box hopper
      Dimensions =12.5cm*10cm*8cm
      Volume     =1000 cm^3
      Mass       =1000*1.15
                 =1150 gms= 1.15kg

 #### Acrylic Sheet mass of seprator      
      Dimensions =23cm*6cm
      Volume     =138 cm^3
      Mass       =158.7*1.15
                 =158.7 gms= 0.1587kg

 #### Acrylic Sheet mass of connector 
      Dimensions          =6cm*6cm
      Number of connector =2 
      Volume              =2 * 12cm^3
      Mass                =24*1.15
                          =27.6 gms= 0.02kg
#### Mass of ping pong balls
     number of ping-pong balls  =8 balls
     mass of one ping-pong ball =2.7gms
     mass of 8 ping-pong ball   =8*2.7gms
                                =21.6 gms=0.02kg
#### Total mass on the Dc motor
     Total mass = 4.030kg + 1.15kg + 0.1587kg + 0.02kg + 0.02kg
                =5.37 kg



### 7.2 Motor sizing 


### 7.2.1 Calculation for DC motor 
## 7.1.2 Force :- 
F = FA + mg [sin(theta) + n cos(theta)]
  = 0 + 0.52173 [ sin(50) + 0.7cos(50)]
  = 0.7 kg-cm
_______________________________________________________________
## Torque = Force x Radius
          = 0.7 x 2.5 
          = 1.75 kg-cm

### Considering factor of safety :- 1.5
## Torque = 1.75 x 1.5 
          = 2.625 kg-cm


###  For Dc Motor 1

 FORCE CALCULATION :

 TORQUE CALCULATION :

### For Dc Motor 2

 FORCE CALCULATION :

 TORQUE CALCULATION :

### For Dc Motor 3

 FORCE CALCULATION :

 TORQUE CALCULATION :

### For Dc Motor 4

 FORCE CALCULATION :

 TORQUE CALCULATION :

### 7.3 Calculation for Adaptor Selection 

### 7.3.1 Dc motor 
<html>
<body>
<!--StartFragment-->

12V | Quantity | Current | Total Current
-- | -- | -- | --
150rpm | 4 | 180mA | 540mA


<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(230, 237, 243); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">We require 12V @ 1A Adaptor</p><!--EndFragment-->
</body>
</html>

### 7.3.2 Arduino 
<html>
<body>
<!--StartFragment-->

5V/9V | Quantity | Current | Total Current
-- | -- | -- | --
Arduino Mega 2560 | 1 | 400mA | 400mA

<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 0px !important; color: rgb(230, 237, 243); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">We require 5V/9V @ 1A Adaptor</p><!--EndFragment-->
</body>
</html>