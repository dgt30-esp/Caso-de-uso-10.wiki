El **caso de uso 10** está dedicado a la información relativa a eventos deportivos.

Este caso de uso pretende recopilar y publicar la información de la localización en tiempo real de todos los eventos deportivos (competiciones ciclistas, eventos de atletismo en carretera, rallies, etc) que puedan afectar a la circulación y seguridad vial
de los usuarios que transitan por las vías del territorio español.

La forma en que la información del vehículo especial llega al usuario final dependerá de la implementación que realice el agente/tercero que consuma la información de la plataforma DGT 3.0 y la publique al usuario a través del sistema de información del vehículo, aplicación móvil, etc.

La plataforma cuenta con dos funcionalidades diferenciadas para la **publicación (envío)** y para la **suscripción (recepción)** de información. La primera es a través de una API REST y la segunda a través de un servicio MQTT en tiempo real.

Tanto la funcionalidad de publicación como de suscripción requieren de certificados de acceso distintos que deben ser solicitados y suministrados por DGT 3.0. Estos certificados, de no haber sido solicitados ya, se deberán solicitar a *[soporte@cmobility30.es](mailto:soporte@cmobility30.es)*.

A continuación se muestran las URLs con las que se accede a cada funcionalidad:

| Modo        | URL                                    | Descripción                                                                                                                           |
| ----------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Publicación | https://pre.cmobility30.es/use-case-10 | Endpoint del entorno de integración de clientes para la publicación (ciertos métodos de publicación serán accesibles para el consumo) |
| Suscripción | mqtt://mqtt.pre.cmobility30.es:8883    | Endpoint del entorno de integración para la suscripción                                                                               |

A continuación se describen las dos funcionalidades.

## Publicación

Este caso de uso dispone de una API REST para la publicación (envío) de los datos por parte de las empresas que así lo deseen. En los siguientes apartados se pueden encontrar los detalles de esta:

- Los detalles generales para realizar una petición:

> [General · (cmobility30.es)](https://gitlab.cs.cmobility30.es/dgt3.0_esp/general/-/wikis/home)

- Información relativa a los métodos específicos del caso de uso:

> [Metodos de publicación](publicacion/Metodos)

**Nota:** *Algunos métodos de publicación para la obtención de información también podrán ser utilizados por los consumidores .*

## Suscripción

Este caso de uso también dispone de un servicio de suscripción (recepción) de datos por parte de las empresas que así lo deseen mediante el protocolo MQTT. A continuación se pueden encontrar los detalles de esta:

**MQTT (MQ Telemetry Transport)** es un protocolo de mensajería que se usa como un método simple y liviano para transferir datos hacia/desde dispositivos de baja potencia.

El protocolo admite un único patrón de mensajería, el patrón **Publicar-Suscribir**: cada mensaje es publicado en un tópico al que se debe suscribir para recibir la información.

La suscripción al servicio de este caso de uso deberá ser mediante el tópico:

> usecase10/events

En el tópico se publican los eventos en formato JSON. Aquí se puede ver un ejemplo:

```json
[
    {
        "type": "Feature",
        "geometry": {
            "type": "LineString",
            "coordinates": [
                [-7.002658884,38.558703309],
                [-7.0026822,38.558659201],
                [-7.002710472,38.558609749],
                [-7.012950265,38.532430147],
                [-7.013053986,38.532339948]
            ]
        },
        "properties": {
            "objectid_1": 1,
            "objectid": 42533,
            "ddtram_cod": 38517,
            "ddcar_codi": "38517",
            "ddcar_deno": "De Valverde de Leganés a BA-139 (Táliga)",
            "ddtram_den": "De Valverde de Leganés a BA-139 (Táliga)",
            "ddtram_tip": "Diputación Provincial o Foral",
            "ddtram_tit": "Excma. Diputación Provincial de Badajoz",
            "ddtram_t_1": "Carretera Convencional",
            "ddtram_lon": 17.082000000000001,
            "pk_ini": 0,
            "pk_fin": 17.021000000000001,
            "idtipovian": "Convencional (Red Local)",
            "ddprov_pro": "Badajoz",
            "ddcom_comu": "Extremadura",
            "color": 0,
            "ddcar_carr": "BA-147",
            "pkinigis": 0,
            "pkfingis": 17021,
            "shape_length": 0.00048861940356070344,
            "timetz": "13:00:00",
            "timetz": "15:30:00",
            "pk_inicio_tram_etp": 13.300000000000001,
            "pk_fin_tram_etp": 16.300000000000001,
            "tipo_vialidad": "Carretera normalizada",
            "cod_vialidad": "RCL",
            "geom": {
                "type": "Feature",
                "id": 1,
                "geometry": {
                    "type": "MultiLineString",
                    "coordinates": [
                        [
                            [-7.00265888399997,38.558703309000066],
                            [-7.002682199999981,38.55865920100007,
                            [-7.002710471999933,38.55860974900003]
                        ],
                        [
                            [-7.012950264999972,38.53243014700007],
                            [-7.013053985999932,38.53233994800007]
                        ],
                        [
                            [-7.013053985999932,38.53233994800007],
                            [-7.012950264999972,38.53243014700007]
                        ],
                        [
                            [-7.002710471999933,38.55860974900003],
                            [-7.002682199999981,38.55865920100007],
                            [-7.00265888399997,38.558703309000066]
                        ]
                    ]
                }
            },
            "tsinicio": "2022-05-28T02:00:00",
            "tsfin": "2022-05-28T02:00:00",
            "evento": "CROSS TRAIL DEHESA Y TORO"
        }
    }
]
```

Schema para publicación de eventos deportivos a través de la plataforma DGT 3.0. Publica la información geométrica del evento junto con sus carreteras, pk y horarios de paso:

- **type** (string): identificador del Feature.

- **geometry**: Colección de geometrias de cada tramo etapa de TR10. Representacion geometrica con  las coordenadas.
  
  - **type**(string): identificador del tipo de geometría.
  
  - **coordinates**: Colección de coordenadas del rutómetro.

- **timestamp** (fecha UTC): fecha y hora en formato UTC del momento en el que el parking se ha actualizado por última vez. Es necesario que no sea un timestamp futuro con respecto a la hora UTC actual. La fecha debe finalizar con el caracter 'Z' que marca que está en UTC

- **properties**: Propiedades del schema para la publicación de eventos deportivos.

- **objectid_1**(integer): Identificador del TramoEtapa

- **objectid**(integer): Identificador del objeto según GIS.

- **ddtram_cod**(int): Identificador oficial del tramo en BDC (Base de Datos de Carreteras)"

- **ddcar_codi**(string): Identificador de la carretera en BDC (Base de Datos de Carreteras)

- **ddcar_deno**(string): Denominación de carretera en BDC (Base de Datos de Carreteras)

- **ddtram_den**(string): Denominación del tramo en base de datos de carreteras

- **ddtram_tip**(string):Tipología del titular del tramo en bases de datos de carreteras

- **ddtram_tit**(string): Nombre del titular del tramo en bases de datos de carreteras

- **ddtram_t_1**(string):Tipología del tramo en base de datos de carreteras

- **ddtram_lon**(integer):Longitud total del tramo en base de datos de carreteras

- **pk_ini**(string): Punto kilométrico de inicio del tramo y oficial del tramo en base de datos de carreteras.

- **pk_fin**(string): Punto kilométrico de fin del tramo y oficial del tramo en base de datos de carreteras.

- **idtipovian**(string): Tipología de la carretera en Bases de datos de carreteras

- **ddprov_pro**(string): Provincia del tramo en base de datos de carreteras

- **ddcom_comu**(string): Comunidad autónoma del tramo en base de datos de carreteras

- **color**(string): Color de vía segun GIS para mapamovilidad.es

- **pkinigis**(integer): Punto kilométrico de inicio del tramo según el GIS.

- **pkfingis**(integer): Punto kilométrico de fin del tramo según GIS.

- **shape_length**(numeric): Longitud de la forma según coordenadas

- **hora_fin_paso**(Time): Horario de paso del último participante

- **hora_inicio_paso**(Time): Horario de paso del primer participante

- **ddcar_carr**(string): Nomenclatura oficial de la carretera en base de datos de carreteras

- **pk_inicio_tram_etp**(integer): Punto kilométrico de inicio de ocupación del tramo 

- **pk_fin_tram_etp**(integer): Punto kilométrico de fin de ocupación del tramo etapa

- **tipo_vialidad**(string): Descripción de la vialidad por la que se ve afectado el tramo

- **cod_vialidad**(string): Código identificativo de la vialidad por la que se ve afectado el tramo

- **geom**(string): Colección de coordenadas del rutometro.

- **tsinicio**(ZonedDateTime): Fecha de inicio de la prueba. 

- **tsfin**(ZonedDateTime): Fecha de fin de la prueba.

- **evento** (número entero): Denominación del evento resuelto en DGT

Ver más información y un ejemplo de conexión [aquí](https://gitlab.cs.cmobility30.es/dgt3.0_esp/general/-/wikis/MQTT).

**Nota:** *La información que se está publicando en el entorno de desarrollo es una simulación con información no real que va cambiando a lo largo del día, de forma que se pueda probar la interface de consumo.*

## Errores

Como se ha indicado anteriormente, todas las respuestas HTTP que no sean **200 – OK**, se pueden considerar **inválidas**. El formato de la respuesta de error es como el siguiente ejemplo:

```json
{
    "status": 401,
    "code": 1,
    "message": "User not found or valid"
}
```

*Esto no aplica para el **Caso de Uso 10 - Eventos deportivos**. La información relativa a los errores en ese caso se puede encontrar aquí.

Estos errores tendrán tres categorías principales:

#### Error de Autentificación

- HTTP Status: **401 - Unauthorized**
  
  | Code | Message                 |
  | ---- | ----------------------- |
  | 1    | User not found or valid |

#### Error de Cliente

- HTTP Status: **400 - Bad Request**
  
  | Code | Message                                                             |
  | ---- | ------------------------------------------------------------------- |
  | 0    | Authenticate                                                        |
  | 2    | Entity ID not found                                                 |
  | 3    | Missing required property                                           |
  | 4    | The entity received cannot be proccessed                            |
  | 5    | Incorrect token received                                            |
  | 6    | Expired token received                                              |
  | 7    | There is an error with the token provided. Please request a new one |
  | 8    | No token received                                                   |
  | 9    | Required request body is missing                                    |
  | 10   | Event is marked as expired by timestamp                             |
  | 11   | Missing request header                                              |
  | 12   | Access denied role                                                  |
  | 13   | Unique key violated                                                 |
  | 14   | There is an error in one or more elements                           |

En el caso de obtener un *error 3 - Missing required property* la respuesta obtenida tendrá un valor en el *message* que nos indicará los campos que faltan por enviar:

```json
{
    "status": 400,
    "code": 3,
    "message": "[cityIne: must not be null, parkingId: must not be null, timestamp: must not be null]"
}
```

#### Error de Servidor

- HTTP Status: **500 - Internal Server Error**
  
  | Code | Message        |
  | ---- | -------------- |
  | 15   | Internal error |
