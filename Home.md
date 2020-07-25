Spring Boot Actuator está disponible desde abril de 2014, junto con el primer lanzamiento de Spring Boot.

Con el lanzamiento de Spring Boot 2 , Actuator ha sido rediseñado y se agregaron nuevos puntos finales emocionantes.

En esencia, Actuator trae características a nuestra aplicación para producción como monitorear nuestra aplicación, recopilar métricas, comprender el tráfico o el estado de nuestra base de datos se vuelve trivial con esta dependencia.

El principal beneficio de esta biblioteca es que podemos obtener herramientas de calidad de producción sin tener que implementar estas características nosotros mismos.

Actuator se utiliza principalmente para exponer información operativa sobre la aplicación en ejecución : estado, métricas, información, volcado, env, etc. Utiliza endpoints HTTP o beans JMX para permitirnos interactuar con ella.

Una vez que esta dependencia está en el classpath, hay varios endpoints disponibles para nosotros de forma inmediata. Como con la mayoría de los módulos Spring, podemos configurarlo o extenderlo fácilmente de muchas maneras.

Para habilitar Spring Boot Actuator solo necesitaremos agregar la dependencia de spring-boot-actuator a nuestro administrador de paquetes. En Maven:

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Esto sigue siendo válido independientemente de la versión de arranque, ya que las versiones se especifican en la Lista de materiales de arranque de Spring (BOM).
