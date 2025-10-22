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

For this problem we have the next comprehension, this application have 3 projects whos complements the system:

#### Diseño Técnico de la API

La aplicación está construida siguiendo principios de arquitectura hexagonal y Domain-Driven Design (DDD), lo que permite una separación clara entre la lógica de negocio, la infraestructura y la exposición de servicios.

Donde se trabajo por modulos con arquitectura de cebolla (por 3 capaz) las cuales , y un modulo compartido entre ellos para 

#### Componentes Claves

``` mermaid
---
title: Ecosystem DDD
---
graph LR;
    A("Domain");
    B("Application");
    C("Adapters");

    A-->B;
    A-->C;
    B-->C;
```

* **Use Cases (application)**: Contienen la lógica de negocio central, como obtener inventario o sincronizar cantidades.
* **Modelos de Dominio (domain)**: Representan las entidades y contratos del negocio, desacoplados de la infraestructura.
* **Adaptadores (infrastructure)**: Implementan controladores REST y repositorios específicos para H2.
* **Configuración y manejo de errores (shared)**: Centraliza excepciones y control de errores global.

#### Concurrencia

* Se implementa bloqueo optimista mediante el campo version en la entidad inventory, para evitar sobrescritura en escenarios concurrentes.

#### Exposición de servicios

* API REST con endpoints para productos e inventario.
* Context path configurado como /api/management-system.

##### Curls para ejecutar en Postman o directamente del cmd

* Listado de Productos disponibles

```
curl -X GET http://localhost:8080/api/management-system/v1/products \
     -H "Accept: application/json"
```

* Listado de Inventario de Productos

```
curl -X GET http://localhost:8080/api/management-system/v1/inventory \
     -H "Accept: application/json"
```

```
curl -X PATCH http://localhost:8080/api/management-system/v1/inventory/P001/1 \
     -H "Content-Type: application/json" \
     -d '{"quantity": 2}'
```

Este comando actualiza el inventario del producto con código P001 y versión 1, estableciendo la cantidad a reducir en 2.

#### Persistencia

* Base de datos H2 embebida.
* Scripts SQL para creación (create_tables.sql) y carga de datos (data.sql).
* Repositorios implementados con Spring Data JPA.

##### Modelo Relacional

Como base del almacenamiento de los datos se tiene el siguiente esquema

``` mermaid
---
title: Diagrama Entidad Relacion (Generado con ayuda de Copilot)
---
erDiagram
    PRODUCT {
        BIGINT id PK "Auto-generated ID"
        VARCHAR code "Unique product code"
        VARCHAR name "Product name"
        TEXT description "Product description"
        BIGINT price "Price in COP"
        TINYINT status "1 = active, 0 = inactive"
        TIMESTAMP createDate "Creation timestamp"
        TIMESTAMP deleteDate "Soft delete timestamp"
    }

    INVENTORY {
        BIGINT id PK "Auto-generated ID"
        INT version "Version control"
        BIGINT product_id FK "References PRODUCT.id"
        INT quantity "Available stock"
        INT discount "Discount applied"
        VARCHAR location "Storage location"
        TINYINT status "1 = active, 0 = inactive"
        TIMESTAMP createDate "Creation timestamp"
        TIMESTAMP deleteDate "Soft delete timestamp"
    }

    PRODUCT ||--o{ INVENTORY : contains
```

### Diagrama de Arquitectura Técnica (Hexagonal + DDD)

``` mermaid
---
title: Diagrama de implementación técnica (Generado con ayuda de Copilot)
---
flowchart TD
    subgraph Domain
        ProductModel[Product]
        InventoryModel[Inventory]
        ProductRepoPort[ProductRepository]
        InventoryRepoPort[InventoryRepository]
    end

    subgraph Application
        CreateProductUseCase
        GetProductUseCase
        DeleteProductUseCase
        UpdateProductUseCase
        GetInventoryUseCase
        SyncInventoryUseCase
    end

    subgraph Infrastructure
        ProductController
        InventoryController
        ProductH2[ProductH2 Repository]
        InventoryH2[InventoryH2 Repository]
        ProductEntity
        InventoryEntity
        SynchronizeInventoryRequest
    end

    subgraph Shared
        ControlAdvice
        Exceptions[Custom Exceptions]
    end

    ProductController --> CreateProductUseCase
    ProductController --> GetProductUseCase
    ProductController --> DeleteProductUseCase
    ProductController --> UpdateProductUseCase

    InventoryController --> GetInventoryUseCase
    InventoryController --> SyncInventoryUseCase
    SyncInventoryUseCase --> SynchronizeInventoryRequest

    CreateProductUseCase --> ProductRepoPort
    GetProductUseCase --> ProductRepoPort
    DeleteProductUseCase --> ProductRepoPort
    UpdateProductUseCase --> ProductRepoPort

    GetInventoryUseCase --> InventoryRepoPort
    SyncInventoryUseCase --> InventoryRepoPort

    ProductRepoPort --> ProductH2
    InventoryRepoPort --> InventoryH2

    ProductH2 --> ProductEntity
    InventoryH2 --> InventoryEntity

    ControlAdvice --> ProductController
    ControlAdvice --> InventoryController
    Exceptions --> ControlAdvice
```

#### Flujo general

1. El cliente realiza una petición HTTP a través de un controlador.
2. El controlador delega la operación al caso de uso correspondiente.
3. El caso de uso interactúa con el repositorio definido en el dominio.
4. La infraestructura implementa ese repositorio y accede a la base de datos.
5. Si ocurre un error, se maneja mediante ControlAdvice y excepciones personalizadas.

### Como parte futura

Para futuras integraciones se podrian tener en cuenta la infraestructura:

``` mermaid
architecture-beta
    group api(logos:aws-lambda)[API]

    service db(logos:aws-aurora)[Database] in api
    service disk1(logos:aws-glacier)[Storage] in api
    service disk2(logos:aws-s3)[Storage] in api
    service server(logos:aws-ec2)[Server] in api

    db:L -- R:server
    disk1:T -- B:server
    disk2:T -- B:db
```

## 📌 Posdata

Durante el desarrollo de este ejercicio, tuve dificultades para comprender completamente los objetivos y el alcance esperado, lo que me llevó a invertir tiempo adicional en interpretar el flujo y los requerimientos planteados. Aunque logré avanzar en la implementación, el tiempo disponible no fue suficiente para perfeccionar todos los aspectos técnicos que me hubiera gustado abordar.

Considero que con mayor claridad en los lineamientos iniciales y un poco más de tiempo, podría haber entregado una solución más robusta y alineada con las expectativas. Aun así, dejo planteadas ideas y estructuras que pueden servir como base para futuras mejoras y extensiones del sistema.
