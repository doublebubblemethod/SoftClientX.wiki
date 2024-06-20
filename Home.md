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
The first paragraph text

### Sub paragraph <a name="subparagraph1"></a>
This is a sub paragraph

## Another paragraph <a name="paragraph3"></a>
The second paragraph text

## Another paragraph <a name="paragraph4"></a>
The second paragraph text

## Another paragraph <a name="paragraph5"></a>
The second paragraph text

## Another paragraph <a name="paragraph6"></a>
The second paragraph text

## Another paragraph <a name="paragraph7"></a>
The second paragraph text
 