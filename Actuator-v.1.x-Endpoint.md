En Actuator v1.x trae su propio modelo de seguridad. Aprovecha las construcciones de Spring Security, pero debe configurarse independientemente del resto de la aplicación.

Además, la mayoría de los puntos finales son sensibles, lo que significa que no son completamente públicos, o en otras palabras, se omitirá la mayoría de la información, mientras que un puñado no es, por ejemplo, /info .

Estos son algunos de los puntos finales más comunes que Boot proporciona listos para usar:

* **/health** : muestra información sobre el estado de la aplicación (un 'estado' simple cuando se accede a través de una conexión no autenticada o detalles completos del mensaje cuando se autentica); no es sensible por defecto
* **/info**: muestra información de aplicación arbitraria; no sensible por defecto
* **/metrics**: muestra información de 'métricas' para la aplicación actual; También es sensible por defecto
* **/trace**: muestra información de seguimiento (de forma predeterminada, las últimas solicitudes HTTP)
Podemos encontrar la lista completa de puntos finales existentes en los documentos oficiales .

## Configuración de endpoints

Podemos personalizar cada punto final con propiedades usando el siguiente formato: endpoint.[Nombre del punto final].[Propiedad para personalizar]

Hay tres propiedades disponibles:

* **id**: mediante el cual se accederá a este punto final a través de HTTP
* **enabled** : si es verdadero, se puede acceder de lo contrario no
* **sensitive** : si es verdadero, entonces necesita la autorización para mostrar información crucial a través de HTTP

Por ejemplo, agregar las siguientes propiedades personalizará el endpoint **/beans**:

```
endpoints.beans.id=springbeans
endpoints.beans.sensitive=false
endpoints.beans.enabled=true
```


## Endpoint /health

El endpoint **/health** se utiliza para verificar el estado o la salud de la aplicación en ejecución. Por lo general, lo ejerce el software de monitoreo para alertarnos si la instancia en ejecución se cae o no es saludable por otras razones. Por ejemplo, problemas de conectividad con nuestra base de datos, falta de espacio en disco ...

Por defecto, los usuarios no autorizados solo pueden ver la información de estado cuando acceden a través de HTTP:
```
{
    "status" : "UP"
}
```
Esta información de salud se recopila de todos los beans que implementan la interfaz **HealthIndicator** configurada en nuestro contexto de aplicación.

Parte de la información devuelta por **HealthIndicator** es de naturaleza confidencial, pero podemos configurar 
```
endpoints.health.sensitive = false
```
 para exponer información más detallada como espacio en disco, conectividad de intermediario de mensajería, comprobaciones personalizadas y más. Solo funciona para las versiones Spring Boot inferiores a 1.5.0. Para 1.5.0 y versiones posteriores, también debemos deshabilitar la seguridad configurando 
```
management.security.enabled = false 
``` 
para el acceso no autorizado.
También podríamos implementar nuestro propio health indicator personalizado, que puede recopilar cualquier tipo de datos de salud personalizados específicos de la aplicación y exponerlos automáticamente a través del punto final /health :

```
@Component("myHealthCheck")
public class HealthCheck implements HealthIndicator {
 
    @Override
    public Health health() {
        int errorCode = check(); // perform some specific health check
        if (errorCode != 0) {
            return Health.down()
              .withDetail("Error Code", errorCode).build();
        }
        return Health.up().build();
    }
    
    public int check() {
    	// Our logic to check health
    	return 0;
    }
}
```
Así es como se vería la salida:
```
{
    "status" : "DOWN",
    "myHealthCheck" : {
        "status" : "DOWN",
        "Error Code" : 1
     },
     "diskSpace" : {
         "status" : "UP",
         "free" : 209047318528,
         "threshold" : 10485760
     }
}
```

## Endpoint /info

También podemos personalizar los datos mostrados por el endpoint **/info**, por ejemplo:

```
info.app.name=Spring Sample Application
info.app.description=This is my first spring boot application
info.app.version=1.0.0
```

Y la salida de muestra:

```
{
    "app" : {
        "version" : "1.0.0",
        "description" : "This is my first spring boot application",
        "name" : "Spring Sample Application"
    }
}
```

## Endpoint /metrics
