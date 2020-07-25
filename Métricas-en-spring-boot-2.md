En Spring Boot 2.0, las métricas internas fueron reemplazadas por soporte de Micrometer. Por lo tanto, podemos esperar cambios importantes. Si nuestra aplicación utilizara servicios métricos como **GaugeService** o **CounterService**, ya no estarán disponibles.

En cambio, se espera que interactuemos directamente con **Micrometer**. En Spring Boot 2.0, obtendremos un bean de tipo **MeterRegistry** autoconfigurado para nosotros.

Además, Micrometer ahora es parte de las dependencias de Actuator. Por lo tanto, deberíamos ser buenos siempre que la dependencia del Actuador esté en el classpath.

Además, obtendremos una respuesta completamente nueva desde el endpoint /metrics :
```
{
  "names": [
    "jvm.gc.pause",
    "jvm.buffer.memory.used",
    "jvm.memory.used",
    "jvm.buffer.count",
    // ...
  ]
}
```
Como podemos observar en el ejemplo anterior, no hay métricas reales como obtuvimos en 1.x.

Para obtener el valor real de una métrica específica, ahora podemos navegar a la métrica deseada, es decir, **/actuator/metrics/jvm.gc.pause** y obtener una respuesta detallada:
```
{
  "name": "jvm.gc.pause",
  "measurements": [
    {
      "statistic": "Count",
      "value": 3.0
    },
    {
      "statistic": "TotalTime",
      "value": 7.9E7
    },
    {
      "statistic": "Max",
      "value": 7.9E7
    }
  ],
  "availableTags": [
    {
      "tag": "cause",
      "values": [
        "Metadata GC Threshold",
        "Allocation Failure"
      ]
    },
    {
      "tag": "action",
      "values": [
        "end of minor GC",
        "end of major GC"
      ]
    }
  ]
}
```
Como podemos ver, las métricas ahora son mucho más exhaustivas. Incluyendo no solo valores diferentes sino también algunos metadatos asociados.