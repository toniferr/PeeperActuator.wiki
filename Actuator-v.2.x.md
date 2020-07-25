En esencia, Actuator trae características a nuestra aplicación para producción <**Monitorear nuestra aplicación, recopilar métricas, comprender el tráfico o el estado de nuestra base de datos se vuelve trivial con esta dependencia.**>

El principal beneficio de esta biblioteca es que podemos obtener herramientas de calidad de producción sin tener que implementar estas características nosotros mismos.

Actuator se utiliza principalmente para exponer información operativa sobre la aplicación en ejecución : estado, métricas, información, volcado, env, etc. Utiliza puntos finales HTTP o beans JMX para permitirnos interactuar con ella.

Una vez que esta dependencia está en el classpath, hay varios puntos finales disponibles para nosotros de forma inmediata. Como con la mayoría de los módulos Spring, podemos configurarlo o extenderlo fácilmente de muchas maneras.

Para habilitar Spring Boot Actuator solo necesitaremos agregar la dependencia de spring-boot-actuator a nuestro administrador de paquetes. En Maven:

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Esto sigue siendo válido independientemente de la versión de arranque, ya que las versiones se especifican en la Lista de materiales de arranque de Spring (BOM).

En Actuator 2.x, se mantiene su intención fundamental, pero simplifica su modelo, extiende sus capacidades e incorpora mejores valores predeterminados.
En primer lugar, esta versión se vuelve independiente de la tecnología. Además, simplifica su modelo de seguridad al fusionarlo con el de la aplicación.
Por último, entre los diversos cambios, es importante tener en cuenta que algunos de ellos se están rompiendo. Esto incluye las solicitudes y respuestas HTTP, así como las API de Java. Además, la última versión admite ahora el modelo CRUD, a diferencia del antiguo modelo de lectura / escritura.

### Soporte tecnológico

Con su segunda versión, Actuator ahora es independiente de la tecnología, mientras que en la versión 1.x estaba vinculado a MVC, por lo tanto, a la API de Servlet. En Actuator 2.x se define su modelo, conectable y extensible sin depender de MVC para esto.

Por lo tanto, con este nuevo modelo, podemos aprovechar MVC y WebFlux como tecnología web subyacente. Además, se podrían agregar tecnologías futuras implementando los adaptadores adecuados.
Por último, JMX sigue siendo compatible para exponer puntos finales sin ningún código adicional.