
# QameleO_conf.h

This file is use to configure the general elements of the sensor, like his name, his modules inside, the differentes backup file...

### 1 - DEFINE THE NAME OF THE QameleO ACCORDING to the DATABASE

To send the sensor data to the server it's important to give it a name. In the 1st part, there is a define for the name.<br>
`#define SENSOR_NAME ""` : to configure the sensor name.

example : <br>
We have a sensor who has name TEST_SENSOR on the server. <br>
In the file QameleO_conf.h :
> // 1 - DEFINE THE NAME OF THE QameleO ACCORDING to the DATABASE
>
> #define SENSOR_NAME "TEST_SENSOR"

<br>

### 2 - DEFINE QameleO INTERNAL COMPONENTS

Every sensors have not the same modules inside, that is why it's important to define which components are inside. To do that, we need to uncomment the line if the module is inside or comment the line if the module isn't here. <br>
To comment a line it's necessary to put `//` at the beginning of the line and to uncomment just remove them.

example : <br>
We have a sensor QameleO with NextPM component and a SHT35 component. In the file QameleO_conf.h, I go to the 2nd part and I uncomment `#define SHT_SENSOR` and `#define NextPM_SENSOR` and I comment `#define DHT_SENSOR` and `#define PMS7003_SENSOR`.
<br>
In the file QameleO_conf.h :
> // 2 - DEFINE QameleO INTERNAL COMPONENTS
>
> //#define DHT_SENSOR <br>
> #define SHT_SENSOR
>
> #define NextPM_SENSOR <br>
> //#define PMS7003_SENSOR

<br>

### 3 - DEFINE log system

The data aren't only send to the server, they are also save on a SD card. The 3rd part contains the names of the files that will be used in the data backup. <br>
`#define FILE_NAME_LOG "datalog.csv"` :  datalog.csv contains all the data collected by the sensor and sent to the server. <br>
`#define FILE_NAME_BUFFER "notsend.csv"` :  notsend.csv contains all data collected by the sensor but not yet sent to the server. <br>
`#define FILE_NAME_SAVE "timesave.csv"` :  timesave.csv contains the times the program has spent running when the program is rebooted.

<br>

### 4 - DEFINE GSM Connection

The data is sent to the server via GSM. In order for the data to be transmitted properly, it is important to have a SIM card. <br>
`#define GSM_PIN_CODE ""` : to configure the pin code of the SIM card. <br>
`#define GSM_APN ""` : to configure the provider of the SIM card. <br>
`#define GSM_USER ""` : <br>
`#define GSM_PASS ""` : <br>
`#define GSM_MQTT_BROKER ""` : to define the server's adress where we want send the data.

example : <br>
On our sensor we have an orange SIM card with pin code 0000 and we want to send the data to the server vmpams.ird.fr . <br>
In the file QameleO_conf.h :
> // 4 - DEFINE GSM Connection
>
> #define GSM_PIN_CODE "0000" <br>
> #define GSM_APN "orange" <br>
> #define GSM_USER "" <br>
> #define GSM_PASS "" <br>
> #define GSM_MQTT_BROKER "vmpams.ird.fr"

<br>

### 5 - DEFINE Period time

In order to avoid taking measurements and sending them continuously, there are measurement times for this. Three times exist. <br>
`#define MEASURE_PERIOD ` :  to configure the frequency at which the sensor will collect data. The time is in minutes. <br>
`#define SEND_PERIOD ` :  to configure the frequency at which the sensor will send the data it has taken. The time is in minutes. <br>
`#define RECEIVE_UNIXTIME_PERIOD ` :  to configure the frequency at which the sensor wants to listen to the server that sends the Unix time. The time is in minutes.

example : <br>
We would like our sensor to take data every 15 minutes, send this data every hour and retrieve the Unix time every 4 hours. <br>
In the file QameleO_conf.h :
> // 5 - DEFINE Period time
>
> #define MEASURE_PERIOD 15 <br>
> #define SEND_PERIOD 60 <br>
> #define RECEIVE_UNIXTIME_PERIOD 240

<br>

### 6 - DEFINE REBOOT DELAY

In case of a problem the sensor will restart itself. But so that it doesn't restart as soon as it encounters a problem we can decide on the number of attempts to be made before restarting. <br>
`#define REBOOT_DELAY ` : to configure the number of attempts.

example : <br>
We would like our sensor to try 5 times before restarting. <br>
In the file QameleO_conf.h :
> // 6 - DEFINE REBOOT DELAY
>
> #define REBOOT_DELAY 5

<br><br><br>

# QameleO_hard_conf.h

The configuration file is linked to the connections of the modules on the sensor. Among other things, it can be used to indicate the pin to which a module is connected.

### 1 - Configuration GSM

The 1st part allows you to configure the GSM part of the QameleO sensor. <br>
`#define GSM_OFF ` : to configure the pin on which OFF is mounted. <br>
`#define GSM_LOWP ` : to configure the pin on which LOWP is mounted <br>
`#define GSM_ON ` : to configure the pin on which ON is mounted <br>
`#define GSM_RESET ` : to configure the pin on which RESET is mounted. <br>
`#define TINY_GSM_MODEM_SIM800` :

It is possible that the SIM card has not been fully configured in the QameleO_conf.h file, in which case a part can be done here. <br>
`#define GSM_PIN_CODE ""` : If GSM_PIN_CODE has not been set, allows you to configure the PIN code of the SIM card. <br>
`#define SMS_TARGET  ""` : <br>
`#define CALL_TARGET ""` : <br>
`#define NETWORK_REGISTER_TIMEOUT 60000L` : If NETWORK_REGISTER_TIMEOUT has not been set, allows the connection time to be configured.

### 2 - Configuration Fan

This 2nd part is here to configure the fan. <br>
`#define FAN_CONTROL_PIN ` : to configure the pin on which the fan is mounted. <br>
`#define FAN_DELAY ` : to configure the time that the fan will run. Time in seconds.



example : <br>
We have a fan mounted on pin 6 and we would like it to run for 10 seconds. <br>
In the file QameleO_hard_conf.h : <br>
> // 2 - Configuration Fan <br>
> #define FAN_CONTROL_PIN 6 <br>
> #define FAN_DELAY 10

<br>

### 3 - Configuration SD

The 3rd part allows you to configure the SD card reader. <br>
`#define SD_CONTROL_PIN ` : to configure the pin on which the SD card reader is mounted.

example : <br>
We have our SD card reader connected to pin 53. <br>
In the file QameleO_hard_conf.h : <br>
> // 3 - Configuration SD <br>
> #define SD_CONTROL_PIN 53

<br>

### 4 - Configuration Humidity & Temperature Sensor

The 4th part allows us to configure our humidity and temperature sensor. There are 2 sensors for humidity and temperature and they are not configured in the same way. <br>
`#define HUMIDITY_TEMP_SWITCH_PIN ` : to configure the pin through which the current for the sensor flows.

This section also has two sub-sections: <br>
    - 4.1 - DHT22_Sensor : This part allows the configuration of the DHT sensor that would be connected to the Arduino board. <br>
    - 4.2 - SHT35_Sensor : This part allows you to configure the SHT35 sensor that would be connected to the Arduino board.

#### 4.1 - DHT22_Sensor

`#define DHT11_PIN ` : to configure the pin to which the DHT sensor is mounted. <br>
`#define DHTTYPE ` : to configure the DHT sensor type.

example : <br>
We have a DHT22 sensor mounted on pin 4. <br>
In the file QameleO_hard_conf.h : <br>
> // 4.1 - DHT22_Sensor <br>
> #define DHT11_PIN 4 <br>
> #define DHTTYPE DHT22

<br>

#### 4.2 - SHT35_Sensor

`#define SDAPIN ` : to configure the pin on which SDA is mounted. <br>
`#define SCLPIN ` : to configure the pin on which SCL is mounted. <br>
`#define RSTPIN ` : to configure the pin on which RST is mounted. <br>
`#define SERIAL ` : to configure the serial port on which the SHT35 sensor and the Arduino board communicate with each other.

example : <br>
In the file QameleO_hard_conf.h : <br>
> //4.2 - SHT35_Sensor <br>
>   #ifdef ARDUINO_SAMD_VARIANT_COMPLIANCE <br>
>     &nbsp;&nbsp;#define SDAPIN  20 <br>
>     &nbsp;&nbsp;#define SCLPIN  21 <br>
>     &nbsp;&nbsp;#define RSTPIN  7 <br>
>     &nbsp;&nbsp;#define SERIAL SerialUSB <br>
>   #else <br>
>     &nbsp;&nbsp;#define SDAPIN  A4 <br>
>     &nbsp;&nbsp;#define SCLPIN  A5 <br>
>     &nbsp;&nbsp;#define RSTPIN  2 <br>
>     &nbsp;&nbsp;#define SERIAL Serial <br>
>   #endif

### 5 - Configuration Dust Sensor

The 5th part allows you to configure the particle sensor. <br>
`#define PMS_CONTROL_PIN ` : to configure the spindle on which the particle sensor is mounted. <br>
`#define PMS_ACQUIRE_DELAY ` : <br>
`#define SerialPMS ` : to configure the serial port on which the particle sensor and the Arduino board communicate with each other.

example : <br>
We have a NextPM sensor connected to pin 8 and it communicates with the board through Serial1. <br>
In the file QameleO_hard_conf.h : <br>
> // 5 - Configuration Dust Sensor <br>
> #define PMS_CONTROL_PIN 8 <br>
> #define PMS_ACQUIRE_DELAY <br>
> #define SerialPMS Serial1
