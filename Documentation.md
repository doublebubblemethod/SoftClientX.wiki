# Table of contents
1. [Connection to the Device (OPC UA Server)](#paragraph1)
2. [Functionalities](#paragraph2)
    1. [Flow Chart](#subparagraph1)
3. [Reading, Writing Data, and Calling Node-Methods](#paragraph3)
4. [Device Twin Data](#paragraph4)
5. [Direct Methods](#paragraph5)
6. [Business Logic](#paragraph6)

## This is the introduction <a name="paragraph1"></a>
Clone the Repository:

`git clone https://github.com/dirrgin/SoftClientX.git`
Navigate to the Project Directory:

`cd projectname`
Create a Virtual Environment (optional but recommended):

```
python -m venv
venv\Scripts\activate
```
Install the Required Modules:

`pip install asyncua asyncio azure.iot.hub azure.iot.device python-dotenv azure.servicebus`
Set Up Environment Variables: Create a `.env` file in the project root directory and add your configuration settings (e.g., service bus access keys, IoT hub connection strings). Also change a value in OPCUA_ENDPOINT environmental variable to your's host IP address.

`touch .env`  

_Example file content:_
```
AZURE_IOT_HUB_CONNECTION_STRING=YourIoTHubConnectionString
AZURE_SERVICE_BUS_CONNECTION_STRING=YourServiceBusConnectionString
QUEUE_CREATE='QueueName'
QUEUE_CONNECTIONS='QueueName'
OPCUA_ENDPOINT='opc.tcp://someipaddress:4840/'
```
Start SoftClientX and SoftManagerX programs.  

If both connection succeed, you will see in the console:
```OPC UA connection success
Device connection success! #occurs multiple times, depending on how many devices you have
```

## Functionalities <a name="paragraph2"></a>
### Device Discovery and Connection:
- Connects newly discovered devices to the production line and Azure IoT Hub.  
- Continuously polls the OPC UA server to obtainUpdates.  
- Sends Device-to-Cloud (D2C) messages and updates the device twin's reported properties.  
- Monitors devices for errors, sends error reports to Azure IoT Hub.    
- Invokes direct methods on devices as needed, enabling remote stop and reset error status.
### Flow Chart <a name="subparagraph1"></a> 
![the screenshot of the sample data](https://github.com/doublebubblemethod/SoftClientX/blob/733efd86f457f9e08faba24e7904c3ad53a63265/chart.jpg)
## Reading, Writing Data, and Calling Node-Methods <a name="paragraph3"></a>
> Lets assume:  `productionLineMachine` is an instance of production line machine and `iotDeviceClient` is a representation (connected to IoT Hub) of the real device.

Useful functions to interact with `productionLineMachine`:  
Update device properties calling a getDevProp() method on a machine object.  
Call a set_prod_rate() method to remotely set a desired production rate. 
Call a reset_err_status() function to reset error status after stopping it. 

Actions that can be issued on a IoT Hub device:  
Sending device-to-cloud (D2C) message to the IoT Hub: 
`await d2c(iotDeviceClient, productionLineMachine)`  
Updating twin's reported properties:  
`await twin_reported(iotDeviceClient, productionLineMachine)`  
Receiving twin's desired properties:  
`await receive_twin_desired(iotDeviceClient, productionLineMachine)`  
Calling direct methods on devices allows for remote operations and commands to be executed:  
`await take_direct_method(iotDeviceClient, productionLineMachine)`  

## Device Twin Data <a name="paragraph4"></a>
![The screenshot of the device twin shows metadata, desired and reported properties.](https://github.com/doublebubblemethod/SoftClientX/blob/a09bc5dd4962bbadd22751308e8f062627200e52/twin.jpg)  

Relevant general Information:

deviceId: Unique identifier for the device. In this example, OPCUA_Device_2_mwvgsu.
etag and deviceEtag: Identifiers for concurrency control.
**status**: Indicates whether the device is enabled or disabled.
statusUpdateTime: Timestamp for the last status update.
connectionState: Current connection state (e.g., Disconnected).
**lastActivityTime**: The last recorded activity timestamp of the device.
**cloudToDeviceMessageCount**: The number of cloud-to-device messages sent.
modelId: Identifier for the device model.  

Properties:

**Desired Properties:**
This section specifies the properties that the cloud application wants the device to follow.
For instance, ProductionRate is set to 40.
Metadata includes timestamps for when these properties were last updated.
**Reported Properties:**
This section contains properties reported by the device, reflecting the actual state of the device.
Example: Errors list showing error statuses, ProductionRate reported as 40.
Metadata reflects the last update times for these reported properties.  

If you want to add properties directly to the device twin, edit the JSON file specifying a value for Production rate field. Simply extend the desired property like this:  
`"ProductionRate" : 100`   

## Direct Methods <a name="paragraph5"></a>
Direct Methods in Azure IoT Hub allow you to remotely control and manage production line devices.  
* The `take_direct_method function` is a listener for method requests from the Azure IoT Hub and handles them using predefined commands.
* The request contains a name of the direct method (payload is not used, meaning it is `None` but you can modify if necessary), if that method exists, corresponding actions are executed.
* As required, there are following direct methods:
  *  emergency_stop: Invokes run_emergency_stop, which stops the machine.
  * reset_err_status: Invokes run_res_err_status, which resets the error status of the machine.  

Response Handling:
After executing the commands, the function prepares a payload with the result.
An HTTP status code (e.g., 200 for success, 404 for an unknown method) is attached to the response.
The response is sent back to the Azure IoT Hub using MethodResponse.create_from_method_request and client.send_method_response.
Note: If an exception occurs during method handling, it is caught and logged.

### Example on calling a direct method
Lets assume, that we want to stop a device. A `method_name` holds the name of the method (can be either "emergency_stop" or "reset_err_status"), a response_timeout_in_seconds variable should be increased to ensure the method will be issued successfully.  
The code will look like this:   
```
stop_method = CloudToDeviceMethod(method_name="emergency_stop", payload=None, response_timeout_in_seconds=14)
registry_manager.invoke_device_method(device_name, stop_method)
```
Having sent this request, SoftClientX Console will show:
```
Direct Method called: emergency_stop
Emergency stop called. Success
```

 