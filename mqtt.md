# **network** Module

## Class **mqtt**

> MQTT stands for MQ Telemetry Transport.
> It is a publish/subscribe, extremely simple and lightweight messaging protocol, designed for constrained devices and low-bandwidth, high-latency or unreliable networks.
> The design principles are to minimise network bandwidth and device resource requirements whilst also attempting to ensure reliability and some degree of assurance of delivery.
> These principles also turn out to make the protocol ideal of the emerging “machine-to-machine” (M2M) or “Internet of Things” world of connected devices, and for mobile applications where bandwidth and battery power are at a premium.

**mqtt** runs in separate thread (FreeRTOS task).

**Standard mqtt** (TCP, port 1883), **Secured mqtt** (TCP over SSL/TLS, port 8883), **mqtt over WebSockets** and **secured mqtt over WebSockets** are all supported.

---

<br>

## Create mqtt instance object:

### mqtt = network.mqtt(name, server [optional_arguments])


Creates the mqtt object.

> mqtt service (mqtt client FreeRTOS task) **will not be started** after creating the mqtt instance.<br>
> It must be started using **`mqtt.start()`** method,


Only the two first arguments are mandatory:

| Argument | Function |
| :---: | :--- |
| **`name`** | string, mqtt identifier, used to identify the mqtt client object, for example in collback functions |
| **`server`** | string, mqtt server (broker) ip address or domain name prefixed with mqtt protocol identifier<br>**`mqtt://`** non secure mqtt connection<br>**`mqtts://`** secure (SSL) mqtt connection<br>**`ws://`** non secure mqtt connection over Websocket<br>**`wss://`** secure (SSL) mqtt connection over Websocket<br> |

Other arguments are **optional**, if entered they must be entered as **kw** arguments (**arg**=**value**):<br>

| Argument | Function |
| :---: | :--- |
| `user` | string, user name if requred by mqtt server<br>default: "" |
| `password` | string, user password if requred by mqtt server<br>default: "" |
| `port` | int, server's mqtt port<br>default: 1883 (_mqtt://_), 8883 (_mqtts://_), 80 (_ws://_), 433 (_wss://_) |
| `autoreconnect` | bool, if True, reconnect to server if disconnected for some reason<br>default: False |
| `clientid` | string, mqtt client id, it is recomended to enter some unique ID<br>default: random id in form of `'mpy_mqtt_id_xxxxxxxx'`, where 'xxxxxxxx' is 8-digit random number |
| `cleansession` | bool, if True, do not use mqtt persistent session feature<br>default: False<br>If `cleansession` is `True`, after `mqtt.stop()` `mqtt.start()` cannot be used. mqtt instance must be freed and new one created |
| `keepalive` | int, Keep Alive interval in seconds<br>default: 120 |
| `lwt_topic` | string, LWT topic; max 32 characters<br>default: None |
| `lwt_msg` | string, LWT message; max 128 characters<br>default: `'offline'`<br>only valid if `lwt_topic` is set |
| `lwt_retain` | bool, LWT retain flag<br>default `0`<br>only valid if `lwt_topic` is set |
| `lwt_qos` | int, LWT QoS level<br>default 0<br>only valid if `lwt_topic` is set |
| `connected_cb` | callback function executed when mqtt is connected to the server<br>argument: `(mqtt_obj, mqtt_name`) |
| `disconnected_cb` | callback function executed when mqtt is disconnected to the server<br>argument: `(mqtt_obj, mqtt_name)` |
| `subscribed_cb` | callback function executed on succesful topic subscription<br>argument: `(mqtt_obj, mqtt_name, topic)` |
| `unsubscribed_cb` | callback function executed when the topic is unsubscribed<br>argument: `(mqtt_obj, mqtt_name, topic)` |
| `published_cb` | callback function executed when the topic is published<br>argument: `(mqtt_obj, mqtt_name, topic, publish_type)` |
| `data_cb` | callback function executed when new subscribed topic data arrives<br>argument: `(mqtt_obj, mqtt_name, topic_name, topic_data)` |
| `client_key` | string, **client** Certicate |
| `cert` | Name of the file containg the **mqtt server** Certificate |


<br>

# Methods

<br>

## mqtt.config([optional_arguments])

Reconfigure the mqtt client object.<br>
All arguments are **optional**, if entered they must be entered as **kw** arguments (**arg**=**value**).<br>
See the optional arguments table above.<br>
Arguments other than callbacks can only be set if mqtt is not connected.
<br>

## mqtt.status()

Returns the status of mqtt client task.

The status is returned as tuple: (num_stat, description).<br>
Possible values are:<br>
`(0, "Unknown")` not yet initialized, service not started<br>
`(1, "Initialized")` service started, not connected<br>
`(2, "Connected")` connected to mqtt server<br>
`(3, "Wait timeout")` timeout waiting for connection<br>

Note: Before issuing any other mqtt command it is recommended to check the mqtt status.
<br>

## mqtt.subscribe(topic [,qos])

Subscribe to the topic, wait max 2 seconds.<br>
Argument **topic** is string, the topic name.<br>
Optional argument **qos** sets the subscribe QoS level. Default is `0`.

Returns `True` if successfully subscribed, `False` if not.
<br>

## mqtt.unsubscribe(topic)

Unsubscribe from the topic, wait max 2 seconds.<br>
Argument **topic** is string, the topic name.

Returns `True` if successfully unsubscribed, `False` if not.
<br>

## mqtt.publish(topic, msg [,qos [, retain]])

Publish message to the topic.<br>
Argument **topic** is string, the topic name; **msg** is string, the topic message.<br>
Optional argument **qos** sets the publish QoS level. Default is `0`.<br>
Optional argument **retain** sets the publish `retain' flag, Default is `0`.

Returns `True` if successfully subscribed, `False` if not.
<br>

## mqtt.stop()

Stop the mqtt client task. Free all used resources.
<br>

## mqtt.start()

Start the stopped mqtt client task.<br>
Only **persistent sessions** (`cleansession` = `False`) can be started after `mqtt.stop()`<br>

<br>

## mqtt.free()

Stop the mqtt client task. Free resources and destroy the mqtt object

<br>

## mqtt.debug(True|False)

Enable or disable printing mqtt log messages.<br>
The desired log level must also be set with `machine.loglevel()`.

<br>

## Example

```python
import network, machine

#machine.loglevel(machine.LOG_DEBUG)

def conncb(res):
    print("mqtt '{}': Connected".format(res[1]))

def disconncb(res):
    print("mqtt '{}': Disconnected".format(res[1]))

def subscb(res):
    print("mqtt '{}': Subscribed to topic '{}'".format(res[1], res[2]))

def unsubscb(res):
    print("mqtt '{}': Un-subscribed from topic '{}'".format(res[1], res[2]))

def pubcb(res):
    print("mqtt '{}': Published to topic {}, type {}".format(res[1], res[2], res[3]))

def datacb(res):
    print("mqtt '{}': Data arrived from topic: {}, Message:\n".format(res[1], res[2]), res[3])


mqtt = network.mqtt("loboris", "mqtt://loboris.eu", user="wifimcu", password="wifimculobo")
#mqtt = network.mqtt("loboris", "mqtt://loboris.eu", user="wifimcu", password="wifimculobo", cleansession=True)
# Set callbacks
mqtt.config(connected_cb=conncb, disconnected_cb=disconncb, subscribed_cb=subscb, unsubscribed_cb=unsubscb, published_cb=pubcb, data_cb=datacb)

#mqtt.debug(True)

# secure connection
# mqtts = network.mqtt("eclipse", "mqtts//iot.eclipse.org", cleansession=True, connected_cb=conncb, disconnected_cb=disconncb, subscribed_cb=subscb, published_cb=pubcb, data_cb=datacb)
# wsmqtt = network.mqtt("eclipse", "ws://iot.eclipse.org:80/ws", cleansession=True, data_cb=datacb)

# Wait until status is: (1, 'Connected')
```

### Test:
```console
```

<br>

## Example connecting to ThingSpeak

```python
import network

def datacb(msg):
    print("[{}] Data arrived from topic: {}, Message:\n".format(msg[0], msg[1]), msg[2])

thing = network.mqtt("thingspeak", "mqtt://mqtt.thingspeak.com", user="anyName", password="ThingSpeakMQTTid", cleansession=True, data_cb=datacb)
# or secure connection
#thing = network.mqtt("thingspeak", "mqtts://mqtt.thingspeak.com", user="anyName", password="ThingSpeakMQTTid", cleansession=True, data_cb=datacb)

thingspeakChannelId = "123456"                           # enter Thingspeak Channel ID
thingspeakChannelWriteApiKey = "ThingspeakWriteAPIKey"   # EDIT - enter Thingspeak Write API Key
thingspeakFieldNo = 1
thingSpeakChanelFormat = "json"

pubchan = "channels/{:s}/publish/{:s}".format(thingspeakChannelId, thingspeakChannelWriteApiKey)
pubfield =  "channels/{:s}/publish/fields/field{}/{:s}".format(thingspeakChannelId, thingspeakFieldNo, thingspeakChannelWriteApiKey)
subchan = "channels/{:s}/subscribe/{:s}/{:s}".format(thingspeakChannelId, thingSpeakChanelFormat, thingspeakChannelWriteApiKey)
subfield = "channels/{:s}/subscribe/fields/field{}/{:s}".format(thingspeakChannelId, thingspeakFieldNo, thingspeakChannelWriteApiKey)

thing.start()
tmo = 0
while thing.status()[0] != 2:
    utime.sleep_ms(100)
    tmo += 1
    if tmo > 80:
        print("Not connected")
        break

# subscribe to channel
thing.subscribe(subchan)

# subscribe to field
thing.subscribe(subfield)

# publish to channel
# Payload can include any of those fields separated b< ';':
# "field1=value;field2=value;...;field8=value;latitude=value;longitude=value;elevation=value;status=value"
thing.publish(pubchan, "field1=25.2;status=On line")

# Publish to field
thing.publish(pubfield, "24.5")
```

