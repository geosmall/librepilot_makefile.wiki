UAVObjects are the object containers of the UAVTalk Protocol.

### Creating UAVObjects
The source code for UAVObjects is automatically generated for both the ground and flight software using the UAVObjectGenerator command line utility, this utility reads an XML definition of the object and its fields and generates the necessary autopilot and GCS source code.

![](https://librepilot.atlassian.net/wiki/download/attachments/8552484/uavobjects.png?version=1&modificationDate=1447583101058&cacheVersion=1&api=v2)

### UAVObjectGenerator Utility
The source code for the UAVObjectGenerator can be found at ground\uavobjgenerator, the most straight forward way to compile this source is by building it on the command line, all you need is a working Qt environment. For example, do this by performing the following:

```c
make uavobjgenerator
```
The compiled binary (uavobjgenerator) will be located in the same folder (for GNU/Linux users). Executing the binary with the "-h" parameter will explain how to use the program (i.e. all the different parameters).
It is suggested it is run from this location, this way it will automatically look for xml files in the correct location and additionally output the files it generates in the right location for both the flight and GCS code.

Usually the UAVObjectGenerator and all UAVObjects for all platforms will be built with just this:

```c
make uavobjects
```
### XML File
The next step is to create the UAVObject definition file. All definition files are located in the shared\uavobjectdefinition directory. Each XML file defines at least a single object. An example file is shown below.

```xml
<xml>
    <object name="GPSPositionSensor" singleinstance="true" settings="false" category="Sensors">
        <description>Raw GPS data from @ref GPSModule.</description>
        <field name="Status" units="" type="enum" elements="1" options="NoGPS,NoFix,Fix2D,Fix3D"/>
        <field name="Latitude" units="degrees x 10^-7" type="int32" elements="1"/>
        <field name="Longitude" units="degrees x 10^-7" type="int32" elements="1"/>
        <field name="Altitude" units="meters" type="float" elements="1"/>
        <field name="GeoidSeparation" units="meters" type="float" elements="1"/>
        <field name="Heading" units="degrees" type="float" elements="1"/>
        <field name="Groundspeed" units="m/s" type="float" elements="1"/>
        <field name="Satellites" units="" type="int8" elements="1"/>
        <field name="PDOP" units="" type="float" elements="1"/>
        <field name="HDOP" units="" type="float" elements="1"/>
        <field name="VDOP" units="" type="float" elements="1"/>
        
 <field name="SensorType" units="" type="enum" elements="1"
options="Unknown,NMEA,UBX,UBX7,UBX8" defaultvalue="Unknown" />
        
 <field name="AutoConfigStatus" units="" type="enum" elements="1"
options="DISABLED,RUNNING,DONE,ERROR" defaultvalue="DISABLED" />
        
 <field name="BaudRate" units="" type="enum" elements="1"
options="2400,4800,9600,19200,38400,57600,115200,230400,Unknown"
defaultvalue="Unknown" />
        <access gcs="readwrite" flight="readwrite"/>
        <telemetrygcs acked="false" updatemode="manual" period="0"/>
        <telemetryflight acked="false" updatemode="periodic" period="1000"/>
        <logging updatemode="manual" period="0"/>
    </object>
</xml>
```