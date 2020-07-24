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