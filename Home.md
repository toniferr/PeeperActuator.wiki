## Actuator

En esencia, Actuator trae características a nuestra aplicación para producción <**Monitorear nuestra aplicación, recopilar métricas, comprender el tráfico o el estado de nuestra base de datos se vuelve trivial con esta dependencia.**>

El principal beneficio de esta biblioteca es que podemos obtener herramientas de calidad de producción sin tener que implementar estas características nosotros mismos.

Actuator se utiliza principalmente para exponer información operativa sobre la aplicación en ejecución : estado, métricas, información, volcado, env, etc. Utiliza puntos finales HTTP o beans JMX para permitirnos interactuar con ella.

Una vez que esta dependencia está en el classpath, hay varios puntos finales disponibles para nosotros de forma inmediata. Como con la mayoría de los módulos Spring, podemos configurarlo o extenderlo fácilmente de muchas maneras.
