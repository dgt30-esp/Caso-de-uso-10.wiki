Este caso de uso dispone de una API REST para la publicación (envío) de los datos existen tres tipos de publicadores:

1. El primero de ellos es TRAZA encargado de la creación y eliminación de los planes con las pruebas deportivas junto con sus recorridos y características. 

2. El segundo son los Organizadores del Evento que utilizando las señales V2, indican la situación en tiempo real de la prueba. 

3. Por último los dispositivos repartidos en la prueba, conos, que indican los diferentes cortes de carreteras que afectan a la prueba en cuestión.

A continuación se describe la información para los publicadores (2) y (3): 

#### Metodos requeridos para la integración con señales V2

##### Actualización de la información dinámica del progreso de un evento deportivo

El evento es la parte principal de esta API de ingesta de datos. Con este evento se podrá actualizar la información dinámica del evento deportivo. Con ella se actualizará la información **recibida por las señales V2** de los coches escoltas situados en la cabeza y la cola del evento deportivo. Se puede diferenciar la información **dinámica** a diferencia de la estática **contiene el campo beaconStart y beaconEnd**.

Información sobre el ***endpoint***:

- Method: POST

- URL: {baseUrl}/v1/tracking/event

- Respuesta:
  
  ```json
  [
   {
    "eventoId": 1,
    "etapaId": 2647,
    "objectid_1": 9,
    "timestamp": "2000-12-12T15:00:00",
    "hdop" : "",
    "speed": "",
    "beaconStart" : {
          "beaconId" : "1",
          "lon" : "-8.103828007999937",
          "lat" : "42.437257490000036"
      },
    "beaconEnd" : {
        "beaconId" : "1",
          "lon" : "-8.103828007999937",
          "lat" : "42.437257490000036"
    }
  }
  ]
  ```
  
    **(*)= Campo requerido**
  
    · **(*)eventoId** (integer):Identificador del evento deportivo

    · **(*)etapaId** (integer): Identificador de la etapa que pertenece a un evento deportivo único definido por el campo _**idEvento**_.

    · **(*)objectid_1** (integer): Identificador del tramo que pertenece a una etapa única definida por el campo _**etapaId**_.
  
    · **(*)timestamp** (Fecha UTC): Fecha y hora en formato UTC del momento en el que el evento se ha generado. Es necesario que sea de un máximo de 30 segundos de antiguedad con respecto a la hora UTC. La fecha debe finalizar con el caracter 'Z' que marca que está en UTC
  
    · **(*)hdop**: Valor DOP para determinar la calidad de la información del GPS. Más información [aquí](https://en.wikipedia.org/wiki/Dilution_of_precision_(navigation))
  
    · **(*)speed** (número decimal): Velocidad en kilómetros por hora a la que se encuentra el elemento en el momento que envía el evento
  
    · **(*)beaconStart**: Campo que contiene la información de los parámetros de la baliza inicial.
  
    · **(*)beaconId** (string): Identificador único de la baliza (por ejemplo, la MAC)
  
    · **(*)lat** (número decimal): latitud de coordenadas de tipo WGS 84 donde se ha generado el evento
  
    · **(*)lon** (número decimal): Longitud de coordenadas de tipo WGS 84 donde se ha generado el evento
  
    · **(*)beaconEnd**:  Campo que contiene la información de los parámetros de la baliza final.
  
    · **(*)beaconId** (string): Identificador único de la baliza (por ejemplo, la MAC)
  
    · **(*)lat** (número decimal): latitud de coordenadas de tipo WGS 84 donde se ha generado el evento
  
    · **(*)lon** (número decimal): Longitud de coordenadas de tipo WGS 84 donde se ha generado el evento

**Nota**: *Si contiene el campo beaconStart y beaconEnd corresponde a información dinámica, si solo contiene el campo beaconStart corresponde a información estática.*

##### Actualización de la información estática del progreso de un evento deportivo

  El evento es la parte principal de esta API de ingesta de datos. Con este evento se podrá actualizar la información dinámica del evento deportivo. Con ella se actualizará la información **recibida por las señales V2** de los coches escoltas situados en la cabeza y la cola del evento. Se puede diferenciar la información **estática** se enviará el siguiente body que a diferencia del dinámico **no contiene el campo beaconEnd**.

Información sobre el ***endpoint***:

- Method: POST

- URL: {baseUrl}/v1/tracking/event

- Actualiza los datos de información estática de un plan deportivo
  
  ```json
  {
   "eventoId": 1,
   "etapaId": 2647,
   "objectid_1": 9,
    "timestamp": "2000-12-12T15:00:00",
    "hdop": "",
    "speed": "",
    "beaconStart": {
      "beaconId": "1",
      "lon": "-8.103828007999937",
      "lat": "42.437257490000036"
    }
  }
  ```
  
  **(*)= Campo requerido**
  
· **(*)eventoId** (integer):Identificador del evento deportivo

· **(*)etapaId** (integer): Identificador de la etapa que pertenece a un evento deportivo único definido por el campo _**idEvento**_.

· **(*)objectid_1** (integer): Identificador del tramo que pertenece a una etapa única definida por el campo _**etapaId**_.
  
  · **(*)timestamp** (Fecha UTC): Fecha y hora en formato UTC del momento en el que el evento se ha generado. Es necesario que sea de un máximo de 30 segundos de antiguedad con respecto a la hora UTC. La fecha debe finalizar con el caracter 'Z' que marca que está en UTC
  
  · **(*)hdop**: Valor DOP para determinar la calidad de la información del GPS. Más información [aquí](https://en.wikipedia.org/wiki/Dilution_of_precision_(navigation))
  
  · **(*)speed**(número decimal): Velocidad en kilómetros por hora a la que se encuentra el elemento en el momento que envía el evento
  
  · **(*)beaconStart**: Campo que contiene la información de los parámetros de la baliza inicial.
  
  · **(*)beaconId** (string): Identificador único de la baliza (por ejemplo, la MAC)
  
  · **(*)lat** (número decimal): latitud de coordenadas de tipo WGS 84 donde se ha generado el evento
  
  · **(*)lon** (número decimal): Longitud de coordenadas de tipo WGS 84 donde se ha generado el evento

**Nota**: *Si solo contiene el campo beaconStart corresponde a información estática, si contiene el campo beaconStart y beaconEnd corresponde a información dinámica.*

#### Metodos requeridos para la integración de conos conectados

##### Publicación de la ubicación de un cono

Los conos se utilizan para cortar las diferentes carreteras que hay en el perímetro de la prueba deportiva. El cono enviará su posicionamiento cada cierto periodo de tiempo. Una vez el cono se desactiva significa que la carretera ha quedado liberada y se puede restablecer la circulación por la misma.

Información sobre el ***endpoint***:

- Method: POST

- URL: {baseUrl}/v1/cone/events

- Respuesta:
  
  ```json
  {
   "actionId": "{{$guid}}",
   "beaconId": "862506044003724",
   "beaconTypeId": 4,
   "timestamp": "{{$isoTimestamp}}",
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

· **(*)vehicleTypeId** (número entero): Identificador del tipo de evento. Posibles valores en /eventTypes. 1 = VAC en camino, 2 = VAC en intervención, 3 = VAC intervención finalizada

· **(*)hdop**: Valor DOP para determinar la calidad de la información del GPS. Más información [aquí](https://en.wikipedia.org/wiki/Dilution_of_precision_(navigation))

· **(*)deviceTypeId**:  Identificador del tipo de dispositivo desde el que se envía la información. El valor es /DeviceTypes. 3= Cono.

· **(*)deviceUseTypeId**:  Identificador del tipo de uso del dispositivo que envía la información. deviceUseTypeId =3 para infraestructura

· **(*)speed** (número decimal): velocidad en kilómetros por hora a la que se encuentra el elemento en el momento que envía el evento

#### 
