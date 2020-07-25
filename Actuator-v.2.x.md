En Actuator 2.x, se mantiene su intención fundamental, pero simplifica su modelo, extiende sus capacidades e incorpora mejores valores predeterminados.
En primer lugar, esta versión se vuelve independiente de la tecnología. Además, simplifica su modelo de seguridad al fusionarlo con el de la aplicación.
Por último, entre los diversos cambios, es importante tener en cuenta que algunos de ellos se están rompiendo. Esto incluye las solicitudes y respuestas HTTP, así como las API de Java. Además, la última versión admite ahora el modelo CRUD, a diferencia del antiguo modelo de lectura / escritura.

### Soporte tecnológico

Con su segunda versión, Actuator ahora es independiente de la tecnología, mientras que en la versión 1.x estaba vinculado a MVC, por lo tanto, a la API de Servlet. En Actuator 2.x se define su modelo, conectable y extensible sin depender de MVC para esto.

Por lo tanto, con este nuevo modelo, podemos aprovechar MVC y WebFlux como tecnología web subyacente. Además, se podrían agregar tecnologías futuras implementando los adaptadores adecuados.
Por último, JMX sigue siendo compatible para exponer endpoints sin ningún código adicional.