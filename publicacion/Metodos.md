Este caso de uso dispone de una API REST para la publicación (envío) de los datos existen tres tipos de publicadores:

1. El primero de ellos es TRAZA encargado de la creación y eliminación de los planes con las pruebas deportivas junto con sus recorridos y características. 

2. El segundo son los Organizadores del Evento que utilizando las señales V2, indican la situación en tiempo real de la prueba. 

3. Por último los dispositivos repartidos en la prueba, conos, que indican los diferentes cortes de carreteras que afectan a la prueba en cuestión.

A continuación se describe la información para los publicadores (2) y (3): 

#### Metodos requeridos para la integración con señales V2

##### Actualización de la información dinámica del progreso de un evento deportivo

El evento es la parte principal de esta API de ingesta de datos. Con este evento se podrá actualizar la información dinámica del evento deportivo. Con ella se actualizará la información **recibida por las señales V2** de los coches escoltas situados en la cabeza y la cola del evento deportivo. La información se enviará con formato del siguiente body con los siguientes campos:

Información sobre el ***endpoint***:

- Method: POST

- URL: {baseUrl}/v1/tracking/event

- Respuesta:
  
```json
{
    "actionId": "CLI_235",
    "beaconId": "cff92179-dc0a-47da-bd9e-5e9c5b14d251",
    "beaconTypeId": 1,
    "timestamp": "2021-03-15T13:34:00.000Z",
    "hdop" : 5,
    "speed": 1.0,
    "lon" : "-7.009654361999935",
    "lat" : "38.52736428400004"
}
```
  
  **\* = Campo requerido**
  
  - **(*) actionId** (texto): identificador único del evento
  
  - **(*) beaconId** (texto): identificador único de la baliza (por ejemplo, la MAC)
  
  - **(*) beaconTypeId** (número entero): identificador del tipo de baliza. Posibles valores en /beaconTypes. 1 = Start, 2 = End, 4 = Unique. El valor (3 = Intermediate) no aplica en este caso de uso. 
  
  - **(*) timestamp** (fecha UTC): fecha y hora en formato UTC del momento en el que el evento se ha generado. Es necesario que sea de un máximo de 30 segundos de antiguedad con respecto a la hora UTC.
  
  - **(*) hdop** (número entero): valor DOP para determinar la calidad de la información del GPS. Más información [aquí](https://en.wikipedia.org/wiki/Dilution_of_precision_(navigation))
  
  - **(*) speed** (número decimal): velocidad en kilómetros por hora a la que se encuentra el elemento en el momento que envía el evento

  - **(*) lon** (número decimal): longitud de coordenadas de tipo WGS 84 donde se ha generado el evento
  
  - **(*) lat** (número decimal): latitud de coordenadas de tipo WGS 84 donde se ha generado el evento

**Nota**: _Para identificar un evento que requiere un seguimiento dinámico (tipo de seguimiento que requiere dos balizas), cada una deberá ser identificada con su respectiva posición en la prueba:_
-  _Si la baliza está en el vehículo de cabeza, el valor del campo **beaconTypeId** será 1= Start._
-  _Si la baliza está en el vehículo de cola, el valor del campo **beaconTypeId** será 2= End._

##### Actualización de la información estática del progreso de un evento deportivo

  El evento es la parte principal de esta API de ingesta de datos. Con este evento se podrá actualizar la información dinámica del evento deportivo. Con ella se actualizará la información **recibida por las señales V2** a medida que se complete el evento. La información se enviará con formato del siguiente body con los siguientes campos:

Información sobre el ***endpoint***:

- Method: POST

- URL: {baseUrl}/v1/tracking/event

- Actualiza los datos de información estática de un plan deportivo
  
```json
{
    "actionId": "CLI_235",
    "beaconId": "cff92179-dc0a-47da-bd9e-5e9c5b14d251",
    "beaconTypeId": 1,
    "timestamp": "2021-03-15T13:34:00.000Z",
    "hdop" : 5,
    "speed": 1.0,
    "lon" : "-7.009654361999935",
    "lat" : "38.52736428400004"
}
```
  
  **\* = Campo requerido**
  
  - **(*)actionId** (texto): identificador único del evento
  
  - **(*)beaconId** (texto): identificador único de la baliza (por ejemplo, la MAC)
  
  - **(*)beaconTypeId** (número entero): identificador del tipo de baliza. Posibles valores en /beaconTypes. 1 = Start, 2 = End, 4 = Unique. El valor (3 = Intermediate) no aplica en este caso de uso. 
  
  - **(*)timestamp** (fecha UTC): fecha y hora en formato UTC del momento en el que el evento se ha generado. Es necesario que sea de un máximo de 30 segundos de antiguedad con respecto a la hora UTC.
  
  - **(*)hdop** (número entero): valor DOP para determinar la calidad de la información del GPS. Más información [aquí](https://en.wikipedia.org/wiki/Dilution_of_precision_(navigation))
  
  - **(*)speed** (número decimal): velocidad en kilómetros por hora a la que se encuentra el elemento en el momento que envía el evento

  - **(*)lon** (número decimal): longitud de coordenadas de tipo WGS 84 donde se ha generado el evento
  
  - **(*)lat** (número decimal): latitud de coordenadas de tipo WGS 84 donde se ha generado el evento

**Nota**: *_Para identificar un evento que requiere un seguimiento estático (tipo de seguimiento que requiere una única baliza), esta deberá ser identificada con un valor del campo **beaconTypeId** de 1= Start._*

#### Metodos requeridos para la integración de conos conectados

##### Publicación de la ubicación de un cono

Los conos se utilizan para cortar las diferentes carreteras que hay en el perímetro de la prueba deportiva. El cono enviará su posicionamiento cada cierto periodo de tiempo. Una vez el cono se desactiva significa que la carretera ha quedado liberada y se puede restablecer la circulación por la misma.

Información sobre el ***endpoint***:

- Method: POST

- URL: {baseUrl}/v1/cone/events

- Respuesta:
  
```json
  {
   "actionId": "CLI_123",
   "beaconId": "862506044003724",
   "beaconTypeId": 4,
   "timestamp": "2021-03-15T13:34:00.000Z",
   "lat": 41.456123,
   "lon": 1.928123,
   "vehicleTypeId": 0,
   "hdop": 1,
   "deviceTypeId": 3,
   "deviceUseTypeId": 3,
   "speed": 0
   }
```

**(*)= Campo requerido**

· **(*)actionId** (string): Identificador único del evento

· **(*)beaconId** (string): Identificador único de la baliza (por ejemplo, la MAC)

· **(*)beaconTypeId** (número entero):  Identificador del tipo de baliza. El único posible valor es  /beaconTypes. 4= Unique

· **(*)timestamp** (Fecha UTC): Fecha y hora en formato UTC del momento en el que el evento se ha generado. Es necesario que sea de un máximo de 30 segundos de antiguedad con respecto a la hora UTC.

· **(*)lat** (número decimal): latitud de coordenadas de tipo WGS 84 donde se ha generado el evento

· **(*)lon** (número decimal): Longitud de coordenadas de tipo WGS 84 donde se ha generado el evento

· **(*)vehicleTypeId** (número entero): Identificador del tipo de vehículo. Para este caso de uso el único valor que aplica dentro de los posibles valores en /eventTypes es ** 0= None** .

· **(*)hdop**: Valor DOP para determinar la calidad de la información del GPS. Más información [aquí](https://en.wikipedia.org/wiki/Dilution_of_precision_(navigation))

· **(*)deviceTypeId**:  Identificador del tipo de dispositivo desde el que se envía la información. El valor es /DeviceTypes. 3= Cono.

· **(*)deviceUseTypeId**:  Identificador del tipo de uso del dispositivo que envía la información. deviceUseTypeId =3 para infraestructura

· **(*)speed** (número decimal): velocidad en kilómetros por hora a la que se encuentra el elemento en el momento que envía el evento

#### 
