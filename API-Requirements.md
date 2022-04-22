The system overview is presented in the following use-case diagram. 
![MOD-Simulation-SUMO - Use Case Diagram](https://user-images.githubusercontent.com/57586819/164554529-15658fd6-5ecc-4758-a7c5-3fdd94d1f9bd.jpg)


This document highlights the primary objectives of the simulation platform. In addition, it lists the required APIs for interacting with the user and make the platform more functional.

**Objective:** 
* Executing urban traffic simulation on user-defined region
* Dynamic traffic 
* Controlling the vehicles on the map during simulation run-time
* Export vehicle logs for further analysis

To achieve the objectives, the following APIs are required. 
1. Specify Simulation Region
2. Define Traffic Flow Density
3. Import Controllable Vehicles
4. Update Vehicles Destination
5. Export Logs

## Specify Simulation Region

The map could be defined as one of the following inputs: 
* OSM File
* Network File
* Custom Region (Drawing the region on the map)

![Diagram - Define Simulation Area](https://user-images.githubusercontent.com/57586819/164554845-902a5675-52dd-4451-b060-91c661250759.jpg)

## Define Traffic Flow Density

We need random traffic on the map. Suggestions are as follows:
* Set the number of vehicles in the region 
* Take OD matrices as input
* Using real-time traffic data from third-party sources

The following XML file shows a sample traffic flow in the map with normal distribution based on time. We have used this file for our sample simulations. 
```xml
<?xml version="1.0" encoding="UTF-8"?>

<routes xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://sumo.dlr.de/xsd/routes_file.xsd">
    <trip id="0" depart="0.00" from="-165217870#1" to="165217870#1"/>
    <trip id="1" depart="1.00" from="455083994#1" to="4320471#9"/>
    <trip id="2" depart="2.00" from="-455083993#3" to="329694554#6"/>
    <trip id="3" depart="3.00" from="165217834#3" to="330150736#0"/>
    <trip id="4" depart="4.00" from="165217827#3" to="4320471#14"/>
    <trip id="5" depart="5.00" from="165217834#3" to="41258971#1"/>
    <trip id="6" depart="6.00" from="-165217827#1" to="465411711#1"/>
    <trip id="7" depart="7.00" from="329384217#5" to="-465411715#2"/>
    <trip id="8" depart="8.00" from="329384217#2" to="-455083994#2"/>
    <trip id="9" depart="9.00" from="4687641#13" to="41258973#2"/>
    <trip id="10" depart="10.00" from="455083994#1" to="330153473#1"/>
    <trip id="12" depart="12.00" from="4320471#14" to="4687641#13"/>
    <trip id="13" depart="13.00" from="455083984#1" to="-40325362#0"/>
    <trip id="14" depart="14.00" from="165337364#6" to="-455083994#2"/>
    <trip id="15" depart="15.00" from="-455083994#2" to="165217870#1"/>
    <trip id="16" depart="16.00" from="329694554#3" to="26026532#1"/>
    <trip id="17" depart="17.00" from="165337364#13" to="546047308#1"/>
    <trip id="18" depart="18.00" from="4320471#12" to="103896396#1"/>
    <trip id="19" depart="19.00" from="1042466504#1" to="329384217#10"/>
    <trip id="20" depart="20.00" from="4320471#8" to="331907543#2"/>
    <trip id="21" depart="21.00" from="4687641#13" to="463825906#1"/>
    <trip id="22" depart="22.00" from="-26026532#1" to="165337364#2"/>
    <trip id="23" depart="23.00" from="165217834#0" to="546047308#1"/>
    <trip id="24" depart="24.00" from="22080579#1" to="4320471#3"/>
    <trip id="25" depart="25.00" from="4886314#1" to="330150434#7"/>
    <trip id="26" depart="26.00" from="165337364#1" to="331907543#3"/>
    <trip id="27" depart="27.00" from="41258974#0" to="48678911#3"/>
    <trip id="28" depart="28.00" from="165217834#3" to="8140256#1"/>
    <trip id="29" depart="29.00" from="-455083994#2" to="-40325362#0"/>
    <trip id="30" depart="30.00" from="4320471#2" to="465408858#1"/>
    <trip id="31" depart="31.00" from="-41258976#2" to="329384217#10"/>
    <trip id="32" depart="32.00" from="37997317#1" to="686625290#4"/>
    <trip id="33" depart="33.00" from="-165217827#2" to="455083980#0"/>
    <trip id="34" depart="34.00" from="37997317#2" to="165217834#6"/>
    <trip id="35" depart="35.00" from="-455083994#2" to="330150434#2"/>
    <trip id="36" depart="36.00" from="686625290#11" to="4687641#4"/>
    <trip id="37" depart="37.00" from="331907542#2" to="103896396#1"/>
    <trip id="38" depart="38.00" from="4687641#9" to="165337364#13"/>
    <trip id="39" depart="39.00" from="4320471#12" to="-465411713#0"/>
    <trip id="40" depart="40.00" from="37997317#2" to="463825906#1"/>
    <trip id="41" depart="41.00" from="-165217827#1" to="165337364#6"/>
    <trip id="42" depart="42.00" from="546047309#0" to="4687641#7"/>
    <trip id="43" depart="43.00" from="20178495#0" to="-41258974#0"/>
    <trip id="44" depart="44.00" from="561690379#0" to="-455083994#2"/>
    <trip id="45" depart="45.00" from="-41258976#2" to="455083994#1"/>
    <trip id="46" depart="46.00" from="-465411709" to="330150435#1"/>
    <trip id="47" depart="47.00" from="165337364#13" to="4687641#2"/>
    <trip id="48" depart="48.00" from="165217834#0" to="330153473#1"/>
    <trip id="49" depart="49.00" from="165217827#3" to="165337364#2"/>
    <trip id="50" depart="50.00" from="4320471#9" to="330150434#2"/>
    <trip id="51" depart="51.00" from="-465408860#1" to="165217827#1"/>
    <trip id="52" depart="52.00" from="41258974#0" to="165217827#2"/>
    <trip id="53" depart="53.00" from="-41258976#2" to="4320471#1"/>
    <trip id="54" depart="54.00" from="48680979#1" to="4687641#1"/>
    <trip id="55" depart="55.00" from="165217870#1" to="4320471#8"/>
    <trip id="56" depart="56.00" from="-465411712#0" to="546047308#1"/>
    <trip id="57" depart="57.00" from="330153472#2" to="463825906#1"/>
    <trip id="58" depart="58.00" from="165217827#1" to="-455083994#2"/>
    <trip id="59" depart="59.00" from="330150434#8" to="330150434#9"/>
</routes>
```

## Import Vehicles
Each vehicle might have one or many stops. So, each vehicle object contains a list of segments. Each segment defines the departure time, stop duration, departure, and destination address. We will be using schedules files to import the vehicles to the simulation. Input is as follows:

```json
[
    {
       "vehicleId": "1",
       "segments": [
          {
             "id": "1",
             "departTime": "10.00",
             "stopDuration": "7200",
             "from": "address",
             "to": "address"
          }
       ]
    }
 ]
```

**Input Types:**

|Attribute Name|Type|
|--------------|------|
|vehicleId|String|
|segments |array |
|segment.id |Int |
|segment.departTime |Int |
|segment.stopDuration |Int |
|segment.from |String |
|segment.to |String |
