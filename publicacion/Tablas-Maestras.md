Estos endpoints devuelven la información sobre los tipos de datos que pueden conformar el evento.

#### Tipos de Baliza

- Method: GET

- URL: {baseUrl}/masterTables/v1/**beaconTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "Vehicle"
      },
      {
          "id": 2,
          "name": "Mobile"
      }
  ]
  ```

#### Tipos de Evento

- Method: GET

- URL: {baseUrl}/masterTables/v1/**eventTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "VAC en camino"
      },
      {
          "id": 2,
          "name": "VAC en intervención"
      },
      {
          "id": 3,
          "name": "VAC intervención finalizada"
      }
  ]
  ```
