En Actuator v1.x trae su propio modelo de seguridad. Aprovecha las construcciones de Spring Security, pero debe configurarse independientemente del resto de la aplicación.

Además, la mayoría de los endpoints son sensibles, lo que significa que no son completamente públicos, o en otras palabras, se omitirá la mayoría de la información, mientras que un puñado no es, por ejemplo, /info .

Estos son algunos de los endpoints más comunes que Boot proporciona listos para usar:

* **/health** : muestra información sobre el estado de la aplicación (un 'estado' simple cuando se accede a través de una conexión no autenticada o detalles completos del mensaje cuando se autentica); no es sensible por defecto
* **/info**: muestra información de aplicación arbitraria; no sensible por defecto
* **/metrics**: muestra información de 'métricas' para la aplicación actual; También es sensible por defecto
* **/trace**: muestra información de seguimiento (de forma predeterminada, las últimas solicitudes HTTP)
Podemos encontrar la lista completa de endpoints existentes en los documentos oficiales .

## Configuración de endpoints

Podemos personalizar cada endpoint con propiedades usando el siguiente formato: 
```
endpoint.[Nombre del endpoint].[Propiedad para personalizar]
```
Hay tres propiedades disponibles:

* **id**: mediante el cual se accederá a este endpoint a través de HTTP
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
También podríamos implementar nuestro propio health indicator personalizado, que puede recopilar cualquier tipo de datos de salud personalizados específicos de la aplicación y exponerlos automáticamente a través del endpoint **/health** :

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

El endpoint de métricas publica información sobre el sistema operativo, la JVM y las métricas de nivel de aplicación . Una vez habilitado, obtenemos información como memoria, montón, procesadores, subprocesos, clases cargadas, clases descargadas, agrupaciones de subprocesos junto con algunas métricas HTTP también.

Así es como se ve la salida de este **endpoint**:
```
{
    "mem" : 193024,
    "mem.free" : 87693,
    "processors" : 4,
    "instance.uptime" : 305027,
    "uptime" : 307077,
    "systemload.average" : 0.11,
    "heap.committed" : 193024,
    "heap.init" : 124928,
    "heap.used" : 105330,
    "heap" : 1764352,
    "threads.peak" : 22,
    "threads.daemon" : 19,
    "threads" : 22,
    "classes" : 5819,
    "classes.loaded" : 5819,
    "classes.unloaded" : 0,
    "gc.ps_scavenge.count" : 7,
    "gc.ps_scavenge.time" : 54,
    "gc.ps_marksweep.count" : 1,
    "gc.ps_marksweep.time" : 44,
    "httpsessions.max" : -1,
    "httpsessions.active" : 0,
    "counter.status.200.root" : 1,
    "gauge.response.root" : 37.0
}
```
Con el fin de recopilar métricas personalizadas, tenemos soporte para **'gauges'**, es decir, instantáneas de datos de un solo valor y **'counters'**, es decir, métricas de aumento/disminución.

Implementemos nuestras propias métricas personalizadas en el endpoint **/metrics**. Por ejemplo, personalizaremos el flujo de inicio de sesión para registrar un intento de inicio de sesión exitoso y fallido:
```
@Service
public class LoginServiceImpl {
 
    private final CounterService counterService;
    
    public LoginServiceImpl(CounterService counterService) {
        this.counterService = counterService;
    }
	
    public boolean login(String userName, char[] password) {
        boolean success;
        if (userName.equals("admin") && "secret".toCharArray().equals(password)) {
            counterService.increment("counter.login.success");
            success = true;
        }
        else {
            counterService.increment("counter.login.failure");
            success = false;
        }
        return success;
    }
}
```
Así es como se vería la salida:
```
{
    ...
    "counter.login.success" : 105,
    "counter.login.failure" : 12,
    ...
}
```
Los intentos de inicio de sesión y otros eventos relacionados con la seguridad están disponibles de inmediato en Actuator como eventos de auditoría.


## Crear endpoint

Además de utilizar los endpoint existentes proporcionados por Spring Boot, también podríamos crear uno completamente nuevo.

En primer lugar, necesitaríamos que el nuevo endpoint implemente la interfaz Endpoint <T> :

```
@Component
public class CustomEndpoint implements Endpoint<List<String>> {
    
    @Override
    public String getId() {
        return "customEndpoint";
    }
 
    @Override
    public boolean isEnabled() {
        return true;
    }
 
    @Override
    public boolean isSensitive() {
        return true;
    }
 
    @Override
    public List<String> invoke() {
        // Custom logic to build the output
        List<String> messages = new ArrayList<String>();
        messages.add("This is message 1");
        messages.add("This is message 2");
        return messages;
    }
}
```

Para acceder a este nuevo endpoint, su ID se usa para mapearlo , es decir, podríamos ejercitarlo presionando **/customEndpoint**.

Salida:
```
[ "This is message 1", "This is message 2" ]
```

## Personalización adicional

Por motivos de seguridad, se puede elegir exponer los endpoint del actuator a través de un puerto no estándar; la propiedad 
```
management.port 
```
se puede usar fácilmente para configurar eso.

Además, como ya mencionamos, en Actuator 1.x. se configura su propio modelo de seguridad, basado en Spring Security pero independiente del resto de la aplicación.
Por lo tanto, podemos cambiar la propiedad 
```
management.address 
```
para restringir dónde se puede acceder a los endpoints desde la red:

```
#port used to expose actuator
management.port=8081 
 
#CIDR allowed to hit actuator
management.address=127.0.0.1 
 
#Whether security should be enabled or disabled altogether
management.security.enabled=false
```

Además, todos los endpoint integrados excepto **/info** son sensibles por defecto. Si la aplicación usa Spring Security, podemos asegurar estos endpoint definiendo las propiedades de seguridad predeterminadas (nombre de usuario, contraseña y rol) en el archivo **application.properties**:

```
security.user.name=admin
security.user.password=secret
management.security.role=SUPERUSER
```
