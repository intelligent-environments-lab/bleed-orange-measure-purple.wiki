## Datafile Download Guidelines
* Each file will ideally contain a year's worth of data.

* The highest resolution frequency will be utilized, and resampling will performed through in pandas dataframes### ## .
* Resources:
  * [TCEQ Yearly Summary Report](https://www.tceq.texas.gov/cgi-bin/compliance/monops/yearly_summary.pl)
  * [PurpleAir](https://www.purpleair.com/sensorlist?exclude=true&nwlat=30.291268505204116&selat=30.272526603783206&nwlng=-97.7717631299262&selng=-97.72423886855452)
## PurpleAir Sensor Network
The network consists of 16 sensors located at UT Austin's main campus. These sensors are installed outdoors on emergency call boxes and have the prefix "PA_II_". The thingspeak api will be used to retrieve data from these sensors.

## TCEQ Sensor Network