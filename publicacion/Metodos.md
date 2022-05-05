Estos *endpoints* son métodos del caso de uso que tienen el objetivo de publicar  información relativa a los eventos deportivos y la publicación de la información de conos.



#### Actualización de la información dinámica del progreso de un evento deportivo

El evento es la parte principal de esta API de ingesta de datos. Con este evento se podrá actualizar la información dinámica del evento deportivo. Con ella se actualizará la información **recibida por las señales V2** de los coches escoltas situados en la cabeza y la cola del evento deportivo. Se puede diferenciar la información **dinámica** a diferencia de la estática **contiene el campo beaconStart y beaconEnd**.

- Method: PUT

- URL: {baseUrl}/v1/tracking/event

- Actualiza los datos dinámicos del evento deportivo
  
  ```json
  [
   {
    "actionId": "1",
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
  
  **(*)= Campo requerido** TBD CHANGE MISSING
  
  · **(*)cityIne**: Identificador del municipio donde se genera el evento según el INE.
  
  · **(*)parkingId**: Identificador del aparcamiento.
  
  · **free**: Plazas libres del aparcamiento.
  
  · **capacity**: Capacidad del aparcamiento.
  
  · **(*)timestamp**: Fecha de actualización de la información.
  
  #### Actualización de la información estática del progreso de un evento deportivo
  
  El evento es la parte principal de esta API de ingesta de datos. Con este evento se podrá actualizar la información dinámica del evento deportivo. Con ella se actualizará la información **recibida por las señales V2** de los coches escoltas situados en la cabeza y la cola del evento. Se puede diferenciar la información **estática** se enviará el siguiente body que a diferencia del dinámico **no contiene el campo beaconEnd**.
  
  - Method: PUT
  
  - URL: {baseUrl}/v1/tracking/event
  
  - Actualiza los datos de información estática de un plan deportivo
    
    ```json
    {
      "actionId": "1",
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
    
    **(*)= Campo requerido** TBD CHANGE MISSING
    
    · **actionId**: Identificador del municipio donde se genera el evento según el INE.
    
    · **timestamp**: Identificador del aparcamiento.
    
    · **hdop**: Plazas libres del aparcamiento.
    
    · **speed**: Capacidad del aparcamiento.
    
    · **beaconStart**: Capacidad del aparcamiento.
    
    · **beaconId**: Capacidad del aparcamiento.
    
    · **lon**: Capacidad del aparcamiento.
    
    · **lat**: Capacidad del aparcamiento.

#### Publicación de la ubicación de un cono

- Method: GET

- URL: {baseUrl}/v1/events

- Respuesta:
  
  ```json
  [
      {
      "actionId": "{{$guid}}",
      "beaconId": "862506044003724",
      "beaconTypeId": 1,
      "timestamp": "{{$isoTimestamp}}",
      "lat": 41.456123,
      "lon": 1.928123,
      "vehicleTypeId": 0,
      "hdop": 1,
      "deviceTypeId": 3,
      "deviceUseTypeId": 3,
      "speed": 0
       }
  ]
  ```

· **(*)cityIne**: Identificador del municipio donde se genera el evento según el INE.

· **(*)parkingId**: Identificador del aparcamiento.

· **free**: Plazas libres del aparcamiento.

· **capacity**: Capacidad del aparcamiento.

· **(*)timestamp**: Fecha de actualización de la información.

#### 
