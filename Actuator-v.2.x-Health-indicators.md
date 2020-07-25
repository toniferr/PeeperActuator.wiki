Al igual que en la versión anterior, podemos agregar indicadores personalizados fácilmente. Frente a otras API, las abstracciones para crear Health endpoints personalizados permanecen sin cambios. Sin embargo, se ha agregado una nueva interfaz **ReactiveHealthIndicator** para implementar controles de salud reactivos .

Este es el control de salud reactiva personalizado:
```
@Component
public class DownstreamServiceHealthIndicator implements ReactiveHealthIndicator {
 
    @Override
    public Mono<Health> health() {
        return checkDownstreamServiceHealth().onErrorResume(
          ex -> Mono.just(new Health.Builder().down(ex).build())
        );
    }
 
    private Mono<Health> checkDownstreamServiceHealth() {
        // we could use WebClient to check health reactively
        return Mono.just(new Health.Builder().up().build());
    }
}
```
Una característica útil de los Health points es que podemos agregarlos como parte de una jerarquía. Por lo tanto, siguiendo el ejemplo anterior, podríamos agrupar todos los servicios derivados bajo un downstream- services de categoría. Esta categoría sería válida siempre que se pudiera acceder a todos los servicios anidados.

Las comprobaciones de estado compuestas están presentes en 1.x a través de **CompositeHealthIndicator**. Además, en 2.x podríamos usar **CompositeReactiveHealthIndicator** para su contraparte reactiva.

A diferencia de Spring Boot 1.x, los endpoints.\<id\>.sensitive han sido eliminados. Para ocultar el informe health completo, podemos aprovechar la nueva 
```
management.endpoint.health.show-details
``` 
 Este flag es falso por defecto.