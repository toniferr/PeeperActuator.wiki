A diferencia de las versiones anteriores, Actuator viene con la mayoría de los puntos finales deshabilitados.
Por lo tanto, los únicos dos disponibles por defecto son **/health** y **/info**.

Si quisiéramos habilitarlos a todos, podríamos establecer 
```
management.endpoints.web.exposure.include = *
```

Alternativamente, podríamos enumerar los puntos finales que deberían estar habilitados.
Actuator ahora comparte la configuración de seguridad con las reglas normales de seguridad de la aplicación. Por lo tanto, el modelo de seguridad se simplifica dramáticamente.
Por lo tanto, para ajustar las reglas de seguridad del Actuator, podríamos agregar una entrada para /actuator/** :

```
@Bean
public SecurityWebFilterChain securityWebFilterChain(
  ServerHttpSecurity http) {
    return http.authorizeExchange()
      .pathMatchers("/actuator/**").permitAll()
      .anyExchange().authenticated()
      .and().build();
}
```

Todos los puntos finales del Actuator ahora se colocan bajo la ruta **/actuador**.
Igual que en la versión anterior, podemos ajustar esta ruta, utilizando la nueva propiedad 
```
management.endpoints.web.base-path=
```

Algunos puntos finales disponibles ( la mayoría de ellos ya estaban disponibles en 1.x),no obstante, se agregaron algunos puntos finales, se eliminaron algunos y se reestructuraron algunos:

* **/auditevents**: enumera los eventos relacionados con la auditoría de seguridad, como el inicio / cierre de sesión del usuario. Además, podemos filtrar por principal o tipo entre otros campos
* **/beans**: devuelve todos los beans disponibles en nuestra BeanFactory . A diferencia de / auditevents , no admite el filtrado
* **/conditions**: anteriormente conocido como / autoconfig , crea un informe de condiciones en torno a la configuración automática
* **/configprops**: nos permite obtener todos los beans de @ConfigurationProperties
* **/env**: devuelve las propiedades del entorno actual. Además, podemos recuperar propiedades individuales
* **/flyway**: proporciona detalles sobre las migraciones de nuestra base de datos Flyway
* **/health**: resume el estado de salud de nuestra aplicación
* **/heapdump**: crea y devuelve un volcado de pila desde la JVM utilizada por nuestra aplicación
* **/info**: devuelve información general. Pueden ser datos personalizados, información de compilación o detalles sobre la última confirmación
* **/liquibase** - se comporta como /flyway pero para Liquibase
* **/logfile**: devuelve registros de aplicaciones normales
* **/loggers**: nos permite consultar y modificar el nivel de registro de nuestra aplicación
* **/metrics**: detalla las métricas de nuestra aplicación. Esto puede incluir métricas genéricas y personalizadas.
* **/prometheus**: devuelve métricas como la anterior, pero formateadas para funcionar con un servidor Prometheus
* **/scheduletasks**: proporciona detalles sobre cada tarea programada dentro de nuestra aplicación
* **/sessions**: enumera las sesiones HTTP dado que estamos usando Spring Session
* **/shutdown**: realiza un apagado correcto de la aplicación
* **/threaddump**: vuelca la información del hilo de la JVM subyacente

## Personalizando el endpoint /info

El endpoint /info permanece sin cambios. Como antes, podemos agregar detalles de git usando la dependencia respectiva de Maven o Gradle :
```
<dependency>
    <groupId>pl.project13.maven</groupId>
    <artifactId>git-commit-id-plugin</artifactId>
</dependency>
```
Del mismo modo, también podríamos incluir información de compilación que incluya nombre, grupo y versión utilizando el complemento Maven o Gradle:
```
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <executions>
        <execution>
            <goals>
                <goal>build-info</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

## Creando un endpoint personalizado

Como señalamos anteriormente, podemos crear endpoints personalizados. Sin embargo, Spring Boot 2 ha rediseñado la forma de lograr esto.

Creemos un endpoint de Actuator para consultar, habilitar y deshabilitar los flags de característicos en nuestra aplicación :
```
@Component
@Endpoint(id = "features")
public class FeaturesEndpoint {
 
    private Map<String, Feature> features = new ConcurrentHashMap<>();
 
    @ReadOperation
    public Map<String, Feature> features() {
        return features;
    }
 
    @ReadOperation
    public Feature feature(@Selector String name) {
        return features.get(name);
    }
 
    @WriteOperation
    public void configureFeature(@Selector String name, Feature feature) {
        features.put(name, feature);
    }
 
    @DeleteOperation
    public void deleteFeature(@Selector String name) {
        features.remove(name);
    }
 
    public static class Feature {
        private Boolean enabled;
 
        // [...] getters and setters 
    }
 
}
```
Para obtener el endpoint, necesitamos un **bean**. En nuestro ejemplo, estamos usando **@Component** para esto. Además, necesitamos decorar este bean con **@Endpoint**.

La ruta de nuestro punto final está determinada por el parámetro id de **@Endpoint**, en nuestro caso, enrutará las solicitudes a **/actuator/features**.

Una vez listo, podemos comenzar a definir operaciones usando:

* **@ReadOperation**: se asignará a HTTP GET
* **@WriteOperation**: se asignará a HTTP POST
* **@DeleteOperation**: se asignará a HTTP DELETE

Cuando se ejecuta la aplicación con el endpoint anterior en nuestra aplicación, Spring Boot la registrará.

Una forma rápida de verificar esto sería verificar los registros:

```
[...].WebFluxEndpointHandlerMapping: Mapped "{[/actuator/features/{name}],
  methods=[GET],
  produces=[application/vnd.spring-boot.actuator.v2+json || application/json]}"
[...].WebFluxEndpointHandlerMapping : Mapped "{[/actuator/features],
  methods=[GET],
  produces=[application/vnd.spring-boot.actuator.v2+json || application/json]}"
[...].WebFluxEndpointHandlerMapping : Mapped "{[/actuator/features/{name}],
  methods=[POST],
  consumes=[application/vnd.spring-boot.actuator.v2+json || application/json]}"
[...].WebFluxEndpointHandlerMapping : Mapped "{[/actuator/features/{name}],
  methods=[DELETE]}"[...]
```

En los registros anteriores, podemos ver cómo WebFlux está exponiendo nuestro nuevo punto final. ¿Cambiaríamos a MVC? Simplemente delegará en esa tecnología sin tener que cambiar ningún código.

Además, tenemos algunas consideraciones importantes a tener en cuenta con este nuevo enfoque:

* No hay dependencias con MVC
* Todos los metadatos presentes como métodos anteriores ( sensibles, habilitados ...) ya no existen. Sin embargo, podemos habilitar o deshabilitar el punto final usando @Endpoint (id = "features", enableByDefault = false)
* A diferencia de 1.x, ya no es necesario extender una interfaz determinada
* A diferencia del antiguo modelo de lectura/escritura, ahora podemos definir operaciones DELETE usando @DeleteOperation

## Extensión de puntos finales existentes

Imaginemos que queremos asegurarnos de que la instancia de producción de nuestra aplicación nunca sea una versión SNAPSHOT. Decidimos hacer esto cambiando el código de estado HTTP del endpoint del Actuador que devuelve esta información, es decir, /info. Si nuestra aplicación resultó ser una SNAPSHOT, obtendríamos un código de estado HTTP diferente.

Podemos extender fácilmente el comportamiento de un endpoint predefinido utilizando las anotaciones **@EndpointExtension**, o sus especializaciones más concretas **@EndpointWebExtension** o **@EndpointJmxExtension**:

```
@Component
@EndpointWebExtension(endpoint = InfoEndpoint.class)
public class InfoWebEndpointExtension {
 
    private InfoEndpoint delegate;
 
    // standard constructor
 
    @ReadOperation
    public WebEndpointResponse<Map> info() {
        Map<String, Object> info = this.delegate.info();
        Integer status = getStatus(info);
        return new WebEndpointResponse<>(info, status);
    }
 
    private Integer getStatus(Map<String, Object> info) {
        // return 5xx if this is a snapshot
        return 200;
    }
}

```

## Habilitar todos los endpoints

Para acceder a los endpoints del actuator utilizando HTTP, debemos habilitarlos y exponerlos. Por defecto, todos los endpoints excepto **/shutdown** están habilitados. Solo los endpoints **/health** e **/info** están expuestos de forma predeterminada.

Necesitamos agregar la siguiente configuración para exponer todos los puntos finales:
```
management.endpoints.web.exposure.include=*
```

Para habilitar explícitamente un endpoint específico (por ejemplo /shutdown), utilizamos:
```
management.endpoint.shutdown.enabled=true
```

Para exponer todos los endpoints habilitados excepto uno (por ejemplo /loggers), utilizamos:

```
management.endpoints.web.exposure.include=*
management.endpoints.web.exposure.exclude=loggers
```