aus Polen, genutzt bei HackAir (https://github.com/piotrkpaul/esp8266-sds011/blob/master/sds011_nodemcu/sds011_nodemcu.ino):  
gPM10(h) = 1 + 0.816∙h^5.83  
gPM2.5(h) = 1 + 0.488∙h^8.60  
  
aus der Literatur (von Norbert, er empfiehlt die Köhler-Formel, h normiert auf 0<h<1):  
gSoneja = 1 + α∙h²/(1-h)  
gHänel = (1-h)-β  
gKöhler = 1 + γ/(1/h-1)  
mit α=0.25, β=0.47, γ=0.22  
  
aus Belgien:  
factorPM10 = 4.56 * (100 – PercRelHum)^-0.65 (mit DHT22 als Luftfeuchte-Sensor, kommt vom RIVM)  
