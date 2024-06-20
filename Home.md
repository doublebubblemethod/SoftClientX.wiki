# Table of contents
1. [Connection to the Device (OPC UA Server)](#paragraph1)
2. [Functionalities](#paragraph2)
    1. [Sub paragraph](#subparagraph1)
3. [Reading, Writing Data, and Calling Node-Methods](#paragraph3)
4. [Device Twin Data](#paragraph4)
5. [Direct Methods](#paragraph5)
6. [Business Logic](#paragraph6)
7. [Samples](#paragraph7)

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
Set Up Environment Variables: Create a `.env` file in the project root directory and add your configuration settings (e.g., service bus access keys, IoT hub connection strings).

`touch .env`  

_Example file content:_
```
AZURE_IOT_HUB_CONNECTION_STRING=YourIoTHubConnectionString
AZURE_SERVICE_BUS_CONNECTION_STRING=YourServiceBusConnectionString
QUEUE_CREATE='QueueName'
QUEUE_CONNECTIONS='QueueName'
```
Connect to a server by typing in your's host IP address into the connection string:
`opcua_endpoint = "opc.tcp://someipaddress:4840/"`

If both connection succeded, you will see in the console:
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


## Another paragraph <a name="paragraph5"></a>
The second paragraph text

## Another paragraph <a name="paragraph6"></a>
The second paragraph text

## Another paragraph <a name="paragraph7"></a>
The second paragraph text
 