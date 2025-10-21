# Challenge - Backend Developer AI

El presente archivo tiene como finalidad explicar cómo se abordó el problema planteado para la solución más optima:

## Optimization of a Distributed Inventory Management System

Según el enunciado se llega las siguiente propuestas:

### - Optimize inventory consistency

Como solución propuesta para la consistencia del inventario se utilizara una estrategia de bloqueo, la cual permitira garantizar la integridad de los datos en escenarios de alta concurrencia, especialmente durante la sincronización de inventario. Se decide utilizar **Bloqueo Optimista** el cual creo que se adapta mejor a la necesidad descrita por el usuario.

**Comparación de estrategias de bloqueo más conocidas:**

| Tipo de bloqueo                      | Descripción                                                                 | Limitaciones                                                                 |
|-------------------------------------|-----------------------------------------------------------------------------|------------------------------------------------------------------------------|
| **Bloqueo pesimista**               | Bloquea el recurso desde el momento en que se accede, evitando modificaciones concurrentes. | Puede generar cuellos de botella, bloqueos prolongados y riesgo de deadlocks. |
| **Bloqueo explícito en base de datos** | Usa comandos como `SELECT ... FOR UPDATE` para bloquear filas específicas. | Requiere soporte del motor de base de datos y puede afectar el rendimiento.  |
| **Bloqueo a nivel de aplicación**   | Se implementa mediante sincronización en el código (por ejemplo, `synchronized` en Java). | No escala bien en sistemas distribuidos y puede ser difícil de mantener.     |
| **Bloqueo optimista**               | No bloquea físicamente; compara versiones antes de actualizar. Ideal cuando los conflictos son poco frecuentes. | Requiere lógica adicional para manejar conflictos, pero mejora la escalabilidad. |

**¿En qué consite el bloqueo optimista?**
El bloqueo optimista es una estrategia de control de concurrencia que no bloquea los registros en la base de datos. En lugar de eso, cada registro incluye un campo de versión (version) que se incrementa con cada actualización. Antes de modificar un registro, el sistema verifica que la versión actual coincida con la esperada. Si no coincide, significa que otro proceso ya modificó el registro, y se lanza una excepción o se rechaza la operación.

**Algunos beneficios que se tienen son:**

* **Sin bloqueos físicos**: No se bloquean filas en la base de datos, lo que mejora el rendimiento.
* **Escalabilidad**: Ideal para sistemas distribuidos o con alta concurrencia.
* **Integridad de datos**: Previene sobrescritura accidental en actualizaciones concurrentes.
* **Simplicidad**: Se basa en comparación de versiones, sin necesidad de mecanismos complejos de locking.

**Flujo de sincronización:**

1. El cliente solicita sincronizar el inventario de un producto con una versión específica.
2. El sistema compara la versión enviada con la versión actual en la base de datos.
3. Si coinciden, se actualiza el inventario y se incrementa la versión.
4. Si no coinciden, se rechaza la operación para evitar sobrescribir cambios concurrentes.

``` mermaid
---
title: Diagrama de Secuencia
---
sequenceDiagram
    participant Cliente
    participant API
    participant BaseDeDatos

    Cliente->>API: Solicita sincronizar inventario con versión actual
    API->>BaseDeDatos: Consulta registro con product_id y versión
    BaseDeDatos-->>API: Devuelve registro si versión coincide
    API->>BaseDeDatos: Actualiza cantidad y versión (+1)
    BaseDeDatos-->>API: Confirmación de actualización
    API-->>Cliente: Respuesta OK

    alt Versión no coincide
        BaseDeDatos-->>API: Error: versión desactualizada
        API-->>Cliente: Rechaza operación (409 Conflict)
    end
```

### - Latency issues

Durante el desarrollo de esta solución, no fue posible implementar una arquitectura orientada a eventos debido a limitaciones de tiempo y a la necesidad de comprender con mayor profundidad el problema planteado. No obstante, se deja constancia de esta decisión como parte del diseño técnico, con miras a su incorporación en futuras versiones del sistema.

Una arquitectura orientada a eventos permite abordar problemas de latencia y escalabilidad en sistemas altamente concurrentes. En este enfoque, los componentes del sistema se comunican mediante eventos en lugar de llamadas directas, lo que favorece el desacoplamiento y la extensibilidad. Cada evento representa una acción significativa dentro del dominio, como por ejemplo: Inventario sincronizado o Producto creado.

La adopción de este patrón facilitaría la integración de nuevos módulos, la trazabilidad de operaciones críticas y la mejora del rendimiento en entornos distribuidos. Su implementación está contemplada como una evolución natural del sistema conforme se desarrollen nuevas funcionalidades.

**Ventadas de usar eventos:**

* **Desacoplamiento**: Los componentes no dependen directamente entre sí.
* **Escalabilidad**: Puedes distribuir eventos en sistemas como Kafka o RabbitMQ.
* **Auditabilidad**: Los eventos pueden ser registrados para trazabilidad (aportando a tener una aplicación más observable).
* **Extensibilidad**: Nuevos comportamientos pueden añadirse sin modificar el código existente.

---

### - API Designed for key inventory operations



## 📌 Posdata

Durante el desarrollo de este ejercicio, tuve dificultades para comprender completamente los objetivos y el alcance esperado, lo que me llevó a invertir tiempo adicional en interpretar el flujo y los requerimientos planteados. Aunque logré avanzar en la implementación, el tiempo disponible no fue suficiente para perfeccionar todos los aspectos técnicos que me hubiera gustado abordar.

Considero que con mayor claridad en los lineamientos iniciales y un poco más de tiempo, podría haber entregado una solución más robusta y alineada con las expectativas. Aun así, dejo planteadas ideas y estructuras que pueden servir como base para futuras mejoras y extensiones del sistema.
