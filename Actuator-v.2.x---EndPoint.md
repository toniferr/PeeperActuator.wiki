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

Podemos encontrar más detalles sobre los nuevos documentos oficiales de Actuator.
Además, de forma predeterminada, todos los puntos finales del Actuator ahora se colocan bajo la ruta **/actuador**.
Igual que en la versión anterior, podemos ajustar esta ruta, utilizando la nueva propiedad 
```
management.endpoints.web.base-path
```

Echemos un vistazo a algunos puntos finales disponibles, la mayoría de ellos ya estaban disponibles en 1.x.

No obstante, se agregaron algunos puntos finales, se eliminaron algunos y se reestructuraron algunos:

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