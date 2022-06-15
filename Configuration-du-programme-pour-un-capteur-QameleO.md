
# QameleO_conf.h

Ce fichier configure les éléments généraux du capteur, comme son nom, les modules présents à l'intérieur, les différents fichiers de sauvegarde...

### 1 - DEFINE THE NAME OF THE QameleO ACCORDING to the DATABASE

Pour être sûr que les données envoyées par le capteur soit bien sauvegardé sur le serveur il faut donner le même nom au capteur que celui qui lui est accordé sur le serveur. Pour cela nous avons un define dans la première rubrique du fichier QameleO_conf.h pour configurer le nom. <br>
`#define SENSOR_NAME ""` : pour configurer le nom du capteur.

exemple : <br>
Nous avons un capteur dont nous avons transmis au serveur le nom de TEST_SENSOR (pour que le serveur puisse sauvegarder ses données). <br>
Dans le fichier QameleO_conf.h :
> // 1 - DEFINE THE NAME OF THE QameleO ACCORDING to the DATABASE
>
> #define SENSOR_NAME "TEST_SENSOR"

<br>

### 2 - DEFINE QameleO INTERNAL COMPONENTS

Tous les capteurs QameleO n'ont pas les même composants à l'intérieur c'est pourquoi il est important de définir quels composants sont présents.
Pour ce faire, il suffit de décommenter la ligne si nous avons ce composant là ou de commenter la ligne si nous n'avons pas ce composant ci. <br>
Pour commenter une ligne il faut mettre `//` au début de la ligne et pour décommenter il suffit de les enlever.

exemple : <br>
Nous avons un capteur QameleO avec dedans un capteur NextPM et un capteur SHT35. Dans le fichier QameleO_conf.h, je vais dans la 2ème rubrique je décommente `#define SHT_SENSOR` et `#define NextPM_SENSOR` et je commente `#define DHT_SENSOR` et `#define PMS7003_SENSOR`.
<br>
Dans le fichier QameleO_conf.h :
> // 2 - DEFINE QameleO INTERNAL COMPONENTS
>
> //#define DHT_SENSOR <br>
> #define SHT_SENSOR
>
> #define NextPM_SENSOR <br>
> //#define PMS7003_SENSOR

<br>

### 3 - DEFINE log system

Les données ne sont pas seulement envoyées au serveur, elles sont aussi sauvegardées en local sur une carte SD. La 3ème rubrique contient les noms des fichiers qui seront utilisés dans la sauvegarde des données. <br>
`#define FILE_NAME_LOG "datalog.csv"` :  datalog.csv contient toutes les données prélevées par le capteur et envoyées au serveur. <br>
`#define FILE_NAME_BUFFER "notsend.csv"` :  notsend.csv contient toutes les données prélevées par le capteur mais qui n'ont pas encore été envoyé au serveur. <br>
`#define FILE_NAME_SAVE "timesave.csv"` :  timesave.csv contient les temps que le programme a passé à s'exécuter en cas de reboot du programme.

<br>

### 4 - DEFINE GSM Connection

Les données sont envoyées au serveur par GSM. Pour que les données se transmettent bien il est important d'avoir une carte SIM. <br>
`#define GSM_PIN_CODE ""` : pour configurer le code pin de la carte SIM. <br>
`#define GSM_APN ""` : pour configurer l'opérateur de la carte SIM. <br>
`#define GSM_USER ""` : <br>
`#define GSM_PASS ""` : <br>
`#define GSM_MQTT_BROKER ""` : pour définir l'adresse de serveur où il faut envoyer les données.

exemple : <br>
Sur notre capteur nous avons une carte SIM orange avec pour code pin 0000 et nous voulons envoyer les donnnées sur le serveur vmpams.ird.fr . <br>
Dans le fichier QameleO_conf.h :
> // 4 - DEFINE GSM Connection
>
> #define GSM_PIN_CODE "0000" <br>
> #define GSM_APN "orange" <br>
> #define GSM_USER "" <br>
> #define GSM_PASS "" <br>
> #define GSM_MQTT_BROKER "vmpams.ird.fr"

<br>

### 5 - DEFINE Period time

Afin d'éviter de prendre des mesures et d'envoyer en continue il existe pour ça des temps de mesures. Trois temps sont pris en compte. <br>
`#define MEASURE_PERIOD ` :  pour configurer la fréquence à laquelle le capteur va prélever les données. Le temps est en minutes. <br>
`#define SEND_PERIOD ` :  pour configurer la fréquence à laquelle le capteur va envoyer les données qu'il a pris. Le temps est en minutes. <br>
`#define RECEIVE_UNIXTIME_PERIOD ` :  pour configurer la fréquence à laquelle le capteur veut écouter le serveur qui envoie l'Unix time. Le temps est en minutes.

exemple : <br>
Nous voudrions que notre capteur prélève des données toutes les 15 minutes, envoie ces données toutes les heures et qu'il récupère l'Unix time toutes les 4h. <br>
Dans le fichier QameleO_conf.h :
> // 5 - DEFINE Period time
>
> #define MEASURE_PERIOD 15 <br>
> #define SEND_PERIOD 60 <br>
> #define RECEIVE_UNIXTIME_PERIOD 240

<br>

### 6 - DEFINE REBOOT DELAY

En cas de problème le capteur redémarrera de lui-même. Mais afin qu'il ne redémarre pas dès qu'il rencontre un problème nous pouvons décider du nombre de tentatives à effectuer avant le redémarrage. <br>
`#define REBOOT_DELAY ` : pour configurer le nombre de tentatives.

exemple : <br>
Nous voudrions que notre capteur essaie 5 fois avant de redémarrer. <br>
Dans le fichier QameleO_conf.h :
> // 6 - DEFINE REBOOT DELAY
>
> #define REBOOT_DELAY 5

<br><br><br>

# QameleO_hard_conf.h

Ce fichier de configuration est en lien avec les branchements des modules présents sur le capteur. Il permet en autres d'indiquer la broche sur laquelle est branché un module.

### 1 - Configuration GSM

La 1er rubrique permet de configurer la partie GSM du capteur QameleO. <br>
`#define GSM_OFF ` : pour configurer la broche sur laquelle est montée OFF. <br>
`#define GSM_LOWP ` : pour configurer la broche sur laquelle est montée LOWP. <br>
`#define GSM_ON ` : pour configurer la broche sur laquelle est montée ON. <br>
`#define GSM_RESET ` : pour configurer la broche sur laquelle est montée RESET. <br>
`#define TINY_GSM_MODEM_SIM800` : 

Il est possible que la carte SIM n’a pas été entièrement configurer dans le fichier QameleO_conf.h, dans ce cas une partie peut être fait ici. <br>
`#define GSM_PIN_CODE ""` : Si GSM_PIN_CODE n'a pas été définie, permet de configurer le code PIN de la carte SIM. <br>
`#define SMS_TARGET  ""` : <br>
`#define CALL_TARGET ""` : <br>
`#define NETWORK_REGISTER_TIMEOUT 60000L` : Si NETWORK_REGISTER_TIMEOUT n'a pas été définie, permet de configurer le délais de connexion.

### 2 - Configuration Fan

La 2ème rubrique est là pour configurer le ventilateur. <br>
`#define FAN_CONTROL_PIN ` : pour configurer la broche sur laquelle est branché le ventilateur. <br>
`#define FAN_DELAY ` : pour configurer le temps que durera le ventilateur. Temps en secondes.

exemple : <br>
Nous avons un ventilateur monté sur la broche 6 et nous voudrions qu'il tourne pendant 10 secondes. <br>
Dans le fichier QameleO_hard_conf.h : <br>
> // 2 - Configuration Fan <br>
> #define FAN_CONTROL_PIN 6 <br>
> #define FAN_DELAY 10

<br>

### 3 - Configuration SD

La 3ème rubrique permet de configurer le lecteur de carte SD. <br>
`#define SD_CONTROL_PIN ` : pour configurer la broche sur laquelle est branché le lecteur de carte SD.

exemple : <br>
Nous avons notre lecteur de carte SD branché sur la broche 53. <br>
Dans le fichier QameleO_hard_conf.h : <br>
> // 3 - Configuration SD <br>
> #define SD_CONTROL_PIN 53

<br>

### 4 - Configuration Humidity & Temperature Sensor

La 4ème rubrique permet de configurer notre capteur d'humidité et de température. Pour prélever l'humidité et la température il existe 2 capteurs et ils ne se configurent pas entièrement de la même manière. <br>
`#define HUMIDITY_TEMP_SWITCH_PIN ` : pour configurer la broche par laquelle le courant pour le capteur passe.

Cette rubrique a aussi deux sous parties : <br>
    - 4.1 - DHT22_Sensor : cette partie permet de configurer le capteur DHT qui serait relié à la carte Arduino. <br>
    - 4.2 - SHT35_Sensor : cette partie permet de configurer le capteur SHT35 qui serait relié à la carte Arduino.

#### 4.1 - DHT22_Sensor

`#define DHT11_PIN ` : pour configurer la broche sur laquelle est branché le capteur DHT. <br>
`#define DHTTYPE ` : pour configurer le type de capteur DHT.

exemple : <br>
Nous avons un capteur DHT22 monté sur la broche 4. <br>
Dans le fichier QameleO_hard_conf.h : <br>
> // 4.1 - DHT22_Sensor <br>
> #define DHT11_PIN 4 <br>
> #define DHTTYPE DHT22

<br>

#### 4.2 - SHT35_Sensor

`#define SDAPIN ` : pour configurer la broche sur laquelle est montée SDA. <br>
`#define SCLPIN ` : pour configurer la broche sur laquelle est montée SCL. <br>
`#define RSTPIN ` : pour configurer la broche sur laquelle est montée RST. <br>
`#define SERIAL ` : pour configurer le port serial sur lequel communique le capteur SHT35 et la carte Arduino entre eux.

exemple : <br>
Dans le fichier QameleO_hard_conf.h : <br>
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

La 5ème rubrique permet de configurer le capteur de particules. <br>
`#define PMS_CONTROL_PIN ` : pour configurer la broche sur laquelle est montée le capteur de particules. <br>
`#define PMS_ACQUIRE_DELAY ` : <br>
`#define SerialPMS ` : pour configurer le port serial sur lequel communique le capteur de particules et la carte Arduino entre eux.

exemple : <br>
Nous avons un capteur NextPM branché la broche 8 et il communique avec la carte par le Serial1. <br>
Dans le fichier QameleO_hard_conf.h : <br>
> // 5 - Configuration Dust Sensor <br>
> #define PMS_CONTROL_PIN 8 <br>
> #define PMS_ACQUIRE_DELAY <br>
> #define SerialPMS Serial1

