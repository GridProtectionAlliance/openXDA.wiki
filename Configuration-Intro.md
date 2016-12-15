There are 2 main areas of configuration: [device configuration](#device-configuration) for openXDA and [user and dashboard configuration](#pq-dashboard-configuration) for the PQ Dashboard.

### Device Configuration
The openXDA database needs to be configured with information on the devices that provide it data. 
The steps to do this are:

1. Create the DeviceDefinitions.xml file. This is done by:
 * Filling out the Excel template for [DFRs](https://github.com/GridProtectionAlliance/openXDA/blob/master/Source/Documentation/Device%20Definitions%20Examples%20&%20Templates/openXDA%20Configuration%20Template%20-%20DFR.xlsx?raw=true) or [PQ Monitors and Relays](https://github.com/GridProtectionAlliance/openXDA/blob/master/Source/Documentation/Device%20Definitions%20Examples%20&%20Templates/openXDA%20Configuration%20Template%20-%20PQ.xlsx?raw=true) and using the [DeviceDefinitionParser](https://github.com/GridProtectionAlliance/DeviceDefinitionParser/releases) to convert the template(s) to a DeviceDefinitions.xml file.
 * **OR**
 * Manually creating the DeviceDefinitions.xml file. Check out the example xml files for      [DFRs](https://raw.githubusercontent.com/GridProtectionAlliance/openXDA/master/Source/Documentation/Device%20Definitions%20Examples%20%26%20Templates/DeviceDefinitionsExample-DFR.xml) and [PQ Monitors and Relays](https://raw.githubusercontent.com/GridProtectionAlliance/openXDA/master/Source/Documentation/Device%20Definitions%20Examples%20%26%20Templates/DeviceDefinitionsExample-PQ.xml) to see what fields are necessary.
* Save the DeviceDefinitions.xml file in the folder where openXDA is installed. (rename the existing file or replace it)
* To configure the database from the DeviceDefinitions.xml file, run the ldconfig.bat script included with openXDA and found in the folder where openXDA is installed. 
* For more detailed information about this process, go to [Configuring openXDA with Test Data](Configuration Test Data).

**Note:** The folder in the watch folder where data for the device is stored, must have the same name as the `device id`in the DeviceDefinitions.xml file in order for openXDA to load data for the device.

### Use Configuration and Dashboard Configuration
Directions on how to configure the PQ Dashboard are in the [PQ Dashboard Wiki](https://github.com/GridProtectionAlliance/PQDashboard/wiki/User%20and%20Dashboard%20Configuration)