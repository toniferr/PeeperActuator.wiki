A partir de Spring Boot 2.2, podemos organizar los health indicators en grupos y aplicar la misma configuración a todos los miembros del grupo. Por ejemplo, podemos crear un grupo de health llamado custom agregando esto a nuestra aplicación. 

Propiedades:
```
management.endpoint.health.group.custom.include=diskSpace,ping
```
De esta forma, el grupo personalizado contiene los indicadores de estado de **diskSpace** y **ping**. Ahora, si llamamos al endpoint /actuator/health, nos informaría sobre el nuevo grupo de health en la respuesta JSON:
```
{"status":"UP","groups":["custom"]}
```
Con los grupos de health, podemos ver los resultados agregados de algunos health indicators. En este caso, si enviamos una solicitud a  /actuator/health/custom , entonces:
```
{"status":"UP"}
```
Podemos configurar el grupo para mostrar más detalles a través de **application.properties**:
```
management.endpoint.health.group.custom.show-components=always
management.endpoint.health.group.custom.show-details=always
```
Ahora, si enviamos la misma solicitud a /actuator/health/custom, veremos más detalles:
```
{
  "status": "UP",
  "components": {
    "diskSpace": {
      "status": "UP",
      "details": {
        "total": 499963170816,
        "free": 91300069376,
        "threshold": 10485760
      }
    },
    "ping": {
      "status": "UP"
    }
  }
}
```
También es posible mostrar estos detalles solo para usuarios autorizados:
```
management.endpoint.health.group.custom.show-components=when_authorized
management.endpoint.health.group.custom.show-details=when_authorized
```
También podemos tener un mapeo de estado personalizado. Por ejemplo, en lugar de una respuesta HTTP 200 OK, puede devolver un código de estado 207:
```
management.endpoint.health.group.custom.status.http-mapping.up=207
```

Aquí le estamos diciendo al Spring Boot que devuelva un código de estado HTTP 207 si el  estado del grupo personalizado es UP.