# Guía de Arquitectura: Clean Architecture & DDD

Este proyecto utiliza una arquitectura basada en capas (Clean Architecture) combinada con conceptos de Diseño Orientado al Dominio (DDD). El objetivo principal es el desacoplamiento de la lógica de negocio de los detalles técnicos (frameworks, bases de datos, interfaces).

## 1. Las Capas de la Arquitectura

El código se organiza en círculos concéntricos donde la dependencia siempre va hacia el interior.

### Capa de Dominio (`src/domain`)
Es el corazón del sistema. Contiene las reglas de negocio que no cambian aunque cambie la tecnología.
- **Entities:** Modelos de datos puros (clases de Python).
- **Services:** Lógica de negocio que coordina las entidades.
- **Schemas / DTOs:** Objetos simples para transferir datos entre capas.
- **Exceptions:** Errores específicos del negocio (ej. `UserAlreadyExists`).

### Capa de Interfaces (`src/interfaces`)
Es el punto de entrada a la aplicación. Su única misión es recibir peticiones y devolver respuestas.
- **Serializers (DRF):** Traducen JSON a objetos del sistema y viceversa.
- **Views:** Controladores que reciben el HTTP Request y llaman a los servicios del dominio.

### Capa de Infraestructura (`src/infraestructure`)
Contiene los detalles de implementación y herramientas externas.
- **Persistence (Models):** Definición de tablas en la base de datos (Django ORM).
- **Repositories:** Implementaciones concretas para guardar y recuperar datos (ej. `DjangoUserRepository`).
- **External Services:** Conexiones con APIs de terceros, sistemas de correo, etc.

---

## 2. Flujo de Datos (Data Flow)

Para mantener el orden, los datos siguen este camino estricto:

1. **Request:** El Frontend (React) envía un JSON al Backend.
2. **Adapter:** El `Serializer` valida el JSON y lo transforma en un `DTO`.
3. **Business Logic:** El `Serializer` llama a un `Domain Service` pasando el `DTO`.
4. **Persistence:** El `Domain Service` usa una interfaz de `Repository` para guardar los datos.
5. **Response:** El resultado vuelve al `Serializer` que lo transforma en el JSON final para el Frontend.

---

## 3. Principios SOLID Aplicados


### 1. **S** - Single Responsibility Principle (Responsabilidad Única)
**Concepto:** Una clase o módulo debe tener una única razón para cambiar.

- **Ejemplo en Código:** Modelo `UserSecurity` (`src/infraestructure/persistence/models/user_security.py`).
- **Aplicación:** Se separó la lógica de seguridad (bloqueos, intentos fallidos) del modelo `User` principal. El modelo `User` gestiona la identidad, mientras que `UserSecurity` gestiona exclusivamente el estado de protección de la cuenta.

### 2. **O** - Open/Closed Principle (Abierto/Cerrado)
**Concepto:** Las entidades de software deben estar abiertas para su extensión, pero cerradas para su modificación.

- **Ejemplo en Código:** Arquitectura de carpetas por `features` en el Frontend.
- **Aplicación:** La estructura permite añadir nuevos módulos (ej. `profile`, `reports`) simplemente creando nuevas carpetas en `src/features/`. No es necesario modificar el código de autenticación existente para extender la funcionalidad de la aplicación.

### 3. **L** - Liskov Substitution Principle (Sustitución de Liskov)
**Concepto:** Los objetos de una subclase deben poder reemplazar a los objetos de la superclase sin alterar la corrección del programa.

- **Ejemplo en Código:** Implementación de Repositorios (ej. `DjangoUserRepository`).
- **Aplicación:** El sistema está diseñado para interactuar con interfaces de persistencia. Si se creara una implementación para MongoDB que cumpla con el contrato del repositorio, podría sustituir a la de Django sin que los servicios de dominio noten el cambio.

### 4. **I** - Interface Segregation Principle (Segregación de Interfaces)
**Concepto:** Los clientes no deben estar obligados a depender de interfaces que no utilizan.

- **Ejemplo en Código:** Uso de DTOs como `UserCreateDTO` (`src/domain/users/schemas.py`).
- **Aplicación:** Los servicios de dominio reciben objetos de datos específicos (DTOs) en lugar de recibir el objeto `Request` de Django o el modelo de base de datos completo. Esto asegura que cada capa solo maneje los datos mínimos necesarios para su función.

### 5. **D** - Dependency Inversion Principle (Inversión de Dependencias)
**Concepto:** Las dependencias deben ser sobre abstracciones, no sobre implementaciones concretas.

- **Ejemplo en Código:** Inyección del repositorio en los servicios de dominio (`src/domain/users/services.py`).
- **Aplicación:** La lógica de alto nivel (creación de usuario) no depende directamente de Django ORM. Depende de una abstracción de repositorio que se le pasa como argumento, permitiendo que la lógica de negocio sea independiente de la tecnología de base de datos elegida.
