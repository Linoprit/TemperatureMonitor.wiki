# ThetaMonitor Wiki

In short, what this thing does: 
Several slaves measure temperature, with DS18B20 network and send their results to a master-station, via NRF24 modules. The master-station is connected to a Raspi, which hosts a database and a PHP-Server (LAMP-Config). With a browser, you can graphically see the temperature-profile of the last 24h. In the database every measurement is stored in 5 minute intervals. Also the slaves can drive a relay, to which a heating can be connected.

The TemperatureMonitor (or Theta-Monitor) runs fine since some years now. Due to some instabilities with DS18B20 measurement, desired sensor extension, I will develop this thing further.

<img src="https://raw.githubusercontent.com/Linoprit/TemperatureMonitor/solut2021/doc/ressources/topologie_01.png" width="600" />