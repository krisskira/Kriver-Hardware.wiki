![Company Logo](https://imageshack.com/a/img924/4600/Pec3uO.jpg)

# Integracion de Paltaformas con _Kriver SmartHome_
Para tener una integracion con **Kriver SmartHome** se debe hacer un request de tipo POST desde la aplicacion y en el Body del request debera enviar el comando a ejecutar.

### Comandos aceptados en el request
Los comandos enviados en el body del request desde la plataforma a integrar deben cumplir con el siguiente formato `INICIO:COMANDO:DATOS:` _e.g._ `CMD:CMD_SSID_AND_PASS,DATA:`.

Los comandos aceptados son los siguientes:

|Comando|Sintax|Parametros|Descripción|
|-------|:-----|:-----:|--------------------|
|`CMD:RS,0:`|`CMD:RS,0:`|`"0": No usado` |Reinicia el dispositivo.
|`CMD:OP,[op][port]:`|`CMD:OP,[1\|0][0-7]:`|`[1:Encender\|0:Apagar][No.Puerto]` |Realiaza Operaciones en el Puerto de Salida.
|`CMD:NC,"SSID","KEY":`|`CMD:NC,"SSID","KEY":`|`SSID:Nombre de la Red,  KEY:Clave.` |Almacena en la EEPROM desde la posicion 0x01 hasta la posicion 0x27 el SSID y Key de la Red donde se conectara.
|`CMD:AP,"SSID","KEY":`|`CMD:AP,"SSID","KEY":`|`SSID:Nombre de la Red,  KEY:Clave.` |Setea directamenete en el ESP8266 el SSID y el Key de la Red en modo AccessPoint.
|`CMD:NM,[ModeConection]:`|`CMD:NM,[1\|2\|3]:`|`ModeConection:  "1":STA, "2":AP, "3":STA/AP` |Almacena en la EEPROM el modo de la conexion.
|`CMD:OS,0:`|`CMD:OP,0:`|`"0": No usado` |Retorna el estado de las salidas del Port En una cadena separada por comas, el ultimo valor hace referencia al modo de funcionamiento.
|`CMD:NO,0NombreChar[10]:`|`CMD:NO,[No.Puerto][NombreChar[10]]:`|`No.Puerto:Numero del puerto, "Nombre":Nombre a mostrar en el menu de Encender y en el menu de apagar`|Guarda en la memoria del dispositivo el nombre asignado a la salida correspondiente este sera visible en los menus de encender y apagar cuando se opera de manera manual el dispositivo.

### Ejemplos de comando enviado en el Body del request y responses

|Comando|Response|Reinicia el Dispositivo|Descripción|
|--------------|:-----------|:-----------:|-----------|
|`CMD:RS,0:`|`{"cmd":"ok"}`|SI|Reinicia el dispositivo.
|`CMD:OP,10:`|`{"cmd":"ok"}`|NO|Enciende el PORT 0.
|`CMD:NC,"myRed","12345678": `|`{"cmd":"ok"}`|SI|Intentara conectarse y almacenar en la eeprom al nombre de la red con key pasados como parametro.
|`CMD:AP,"myRed","12345678":`|`{"cmd":"ok"}`|SI|Establece en la memoria del ESP8266 el SSID de la red AP con key pasados como parametro.
|`CMD:NM,3:`|`{"cmd":"ok"}`|SI|Establece el modo de conexion en la red.
|`CMD:OS,0:`|`{"0":0,...,"7":0,"M":3}`|NO|Retorna el estado de los puertos de salida y el modo de trabajo en la red.
|`CMD:NO,0Alcoba Inv:`|`{"cmd":"ok"}`|NO|Asigna el nombre de "Alcoba Inv" al puerto 0, este nombre es reflejado en los menus Encender y Apagar.