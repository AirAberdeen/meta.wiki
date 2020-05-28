This section aims to provide scopes for work to be carried out by individuals or groups (eg. university projects) that would improve the hardware, firmware, data gathering, or data manipulation side of the project.  

People should feel free work on these at any time but to receive funding from us or guidance we would expect an initial proposal document to be provided to info@airaberdeen.org. 

# Assumptions & Dependencies
When developing your project & proposal consider the following: 
* AirAberdeen is not working in isolation. Most of the challenges listed below are being discussed on the luftdaten Mattermost site [here](http://chat.luftdaten.info/airquality). It is assumed you will engage with them from the start of your project.
* Keep any costs low
  * We’re currently ~ £40 (~ €50) per sensor box
  * We have previously discussed creating a few "higher performance" units but if this is the focus of your project you should make that clear from the start.
* We can get cheap or free server/web hosting as a charity under Code The City.
* Keep power consumption low (devices are currently usb powered)
* When modifying hardware design ensure it is simple for others to follow. Update the build guides or create new ones. 
* Consider Consider how data would be integrated into the existing system
* Involve the existing community. 

# Writing a Proposal
Your proposal should include:
* **Background**
  * Show you are familiar with the existing project and understand the problem.
  * Include any prior work that has been done either by yourself or others.
  * Spending time on this will prevent you duplicating the effort of others.
  * Consider if you can build on existing work rather than starting from scratch.
* **Objectives**
  * Give specific measurable objectives (S.M.A.R.T.)
  * Don’t give too many
* **Scope**
  * Detail what will be and what will not be included in your project. 
* **Time frame**
  * Detail your project phases and when you hope to achieve them
  * A full project breakdown is not required just a high level
* **Project Budget**
  * If your project needs funding detail what is will be used for
* **Key Stakeholders**
  * Detail Key stakeholders you have identified.
  * As this is part of an international effort, we expect you to reach out to the community and identify key people you want to involve, keep informed or seek guidance from.
---
# Challenges

![AQA Stack Diagram](https://www.airaberdeen.org/wp-content/uploads/2019/06/thestack-1024x724.png)
## Sensor Upgrades
### DHT22 to BME280 upgrade
Our initial sensor build used DHT22 temperature & humidity sensors. But we quickly found that these sensor (specifically the humidity part) degraded over time when exposed to the Scottish elements. This results in the humidity reading 100%RH on these sensors after a few months. 

Once this was known about we changed the build to use BME280 sensors. These seem to be better long-term with the added benefit of providing pressure data along side temperature and humidity. 

**Problem:** We would like to review this hardware change and check that it has indeed improved things. The scope of this would extend to looking at any lifetime degradation to BME280 such that we could do preventive maintenance. It may also be interesting to do some fault analysis on faulty DHT22 and establish the root cause.

### Fog reduction / heating elements
The SDS011 sensor we use for particulate monitoring effectively shines a laser through some sampled air and counts the number of particulates of a certain size (PM10 (<10μm) and PM2.5(<2.5μm)). But it is unable to distinguish between dust particles and water vapor. Thus on days with fog we get very high readings from our sensors.

We had initially hoped to mathematically remove the water vapour through use of the DHT22/BME280 temperature pressure humidity sensor. Roughly the idea was:

> RealPM10 = Recorded_PM10 - WaterVapor

But there was little information to how to accurately do this. We found a few questionable formulas but nothing founded in well researched testing as far as we can tell.

* https://github.com/opendata-stuttgart/meta/wiki/Luftfeuchte-Korrektur

There has been work by others in building a heated chamber to remove water vapor so called "Anti-Fog" systems: 
* https://nettigo.eu/products/nettigo-air-monitor-heca-ptc-heating-element-control-assembly
* https://github.com/opendata-stuttgart/sensors-software/issues/333#issuecomment-461621824

**Problem:** We would like either a repeatable "Anti-Fog" system to be built, tested and documented. And/or for a good mathematical model to be constructed that can help us remove the effects of fog from the data.

### Power (Solar, wind, batteries,..)
Currently the sensors are powered from USB. USB cables tend to be limited to 5m due to data restrictions. (We are not using USB for data transmission, we just use the 5v power lines. So 5m limit is just a problem of cable availability). This 5m cable seems to prevent some people from being able to mount their sensors in a good location outdoors (roughly head height near a path).

**Problem:** Find a suitable longer USB cable option (or cable converter). Or look at reducing power of the unit and running off batteries with possible energy from solar or wind. This problem could be connected with LoraWan where units are deployed in public spaces.    

### LoraWan
LoraWan is Low Power Wide Area Network protocol designed for connecting battery powered devices.  
* https://www.thethingsnetwork.org/community/aberdeen/

There are 3 LoraWan Gateway in Aberdeen (2 covering the city center and 1 in Dyce)  

There are ongoing projects to add LoraWan to the sensors in what SENSOR.COMMUNITY are calling "Sensor Kit #2"
**Problem:** Really we're just waiting for SENSOR.COMMUNITY to update the firmware and hardware required. In the short term we should make sure we have the ability to connect the existing LoraWan Networks.  

### PCB / Chassis design updates
We have chosen to use a different chassis for our build than drain pipe used in the official "Sensor Kit #1" because it's cheaper and should help reduce moisture on the electronics. We may need to update our design for LoraWan or if we solve the humidity problem.

It may also be worth reviewing if a more integrated PCB solution could be made to ease building.

**Problem:** Review chassis and PCB designs. Consider cost strongly here.

### Weather Sensors (temperature, relative humidity, precipitation, air pressure, wind direction and wind speed)
SENSOR.COMMUNITY has other projects for weather sensors we should get involved with. How can we build these effectively on a low budget.
In the shorter term we could use DarkSky or another data source for weather data.

### Noise level (sound) sensors
SENSOR.COMMUNITY are looking at adding noise sensors to their sensors. We should get involved.

### Traffic monitor
Could we add some traffic counters to our networks. Low power laser, infrared or sonar?

### Gas sensors (CO2, CO, NO2, Methan, VOC,...) sensors
There are other cheap gas sensors we should look at incorporating:
* https://uk.rs-online.com/web/p/air-quality-sensors/1730307/
* https://uk.rs-online.com/web/p/air-quality-sensors/1346671/

## Data Wrangling

### Data Accessibility, Storage and APIs
There exist APIs for recent data but getting historically data is a pain as it is archived.
* https://github.com/opendata-stuttgart/meta/wiki/APIs
* http://archive.luftdaten.info/

Some work was started by @gavbarnett here (check out the wiki more than the code as it highlights the considerations made in the design):
* https://github.com/CodeTheCity/CTC16-Data-Gathering/

One way of solving this is to build a new server and have our Aberdeen sensors point there instead of luftdaten. But this is not ideal as it complicates the device set-up and might mean data doesn't get posted to luftdaten (SENSOR.COMMUNITY). 

I think the best idea would be to propose an update to the existing API's listed on opendata-stuttgart. Spend time understanding their code and database set-up and then in discussion with them propose and design a more flexible solution. Possibly more aligned with the CTC16-Data-Gathering project but likely using InfluxDB as a back end. 

**Problem:** There is a lot of data! Especially if you consider a general world-wide solution. Design a fix! We think this is a hard enough problem without getting into data filtering and correction algorithms. In the short term we could mirror the luftdaten server locally (you would need to set-up a server) but it would probably take days or weeks to copy all the data.      

## Public Services
### Alerts / Reports
Send notification when air quality dips below EU levels. Or when a sensor goes down. Tweet at local radio stations for certain alerts.

### Visualizations

* https://deutschland.maps.sensor.community/#12/57.1417/-2.1204

### Data Predictions AI
This is the fun stuff! Unfortunately to get here we need good data storage and possibly APIs. 
The idea here is to use historic data to train the AI and then based on upcoming weather forecasts or other data make a predication about air quality over the next few hours or days at a given location. 