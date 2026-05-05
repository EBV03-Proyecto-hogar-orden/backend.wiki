# 🚀 SPRINT 2

---

## 1. Objetivo del Sprint

Implementar mejoras estructurales y arquitectónicas en el sistema, fortaleciendo la calidad del código mediante la aplicación de principios de diseño, así como la definición de la arquitectura a través de modelos conceptuales y técnicos.

---

## 2. Entrega 1 Corregida

### 2.1 Ajustes Realizados

- Corrección en la definición de entidades del modelo de dominio  
- Mejora en la estructura de clases del sistema  
- Refinamiento de historias de usuario  
- Optimización de la organización del código  

---

### 2.2 Justificación de Cambios

Los ajustes realizados responden a la necesidad de mejorar la claridad conceptual del sistema, así como de optimizar su mantenibilidad y escalabilidad. Se corrigieron inconsistencias detectadas en el Sprint 1, logrando una estructura más robusta y alineada con buenas prácticas de ingeniería de software.

---

## 3. Diagrama de Actividades

### HU-1: Registrar cuenta de usuario.
<img width="791" height="1591" alt="DiagramasUMLHogarEnOrden-US-01 drawio" src="https://github.com/user-attachments/assets/47641e3c-ea36-4836-80fb-702561a2d681" />

### HU-02: Inicio de sesión
<img width="1031" height="991" alt="DiagramasUMLHogarEnOrden-US-02 drawio" src="https://github.com/user-attachments/assets/a0193dde-ba11-4321-aff2-7720174b5fa1" />

### HU-06: Crear grupo familiar
<img width="602" height="1041" alt="DiagramasUMLHogarEnOrden-US-06 drawio" src="https://github.com/user-attachments/assets/7753e634-f61a-4ec7-8ba6-a69349d14e1f" />

### HU-12: Actualizar estado de una tarea.
<img width="642" height="1361" alt="DiagramasUMLHogarEnOrden-US-12 drawio" src="https://github.com/user-attachments/assets/199f3e83-dba6-4e4a-87ef-24466cfe318b" />


---

## 4. Aplicación de Principios SOLID

| Principio | Evidencia en el Código |
|----------|------------------------|
| SRP (Single Responsibility Principle) | Cada clase tiene una única responsabilidad, por ejemplo, la clase `TareaService` gestiona únicamente la lógica de tareas |
| OCP (Open/Closed Principle) | El sistema permite extender funcionalidades sin modificar código existente |
| LSP (Liskov Substitution Principle) | Las clases derivadas pueden sustituir a sus clases base sin afectar el funcionamiento |
| ISP (Interface Segregation Principle) | Interfaces específicas para cada funcionalidad |
| DIP (Dependency Inversion Principle) | Uso de abstracciones en lugar de dependencias concretas |

---

## 5. Modelo C4

### Nivel 1 – Contexto

<img width="501" height="361" alt="Diagrama sin título-Contexto drawio" src="https://github.com/user-attachments/assets/6780ac22-dfef-4540-8a03-482754fa5996" />

### Nivel 2 - Contenedor

<img width="685" height="861" alt="Diagrama sin título-Contenedor drawio" src="https://github.com/user-attachments/assets/7148a6e7-d2e4-4c7f-8409-9a752a5cef38" />

### Nivel 3 - Componente

<img width="841" height="1281" alt="Diagrama sin título-Componente drawio" src="https://github.com/user-attachments/assets/1e100f6d-a7cd-4c70-8df6-eeed299fc061" />


---

### Nivel 2 – Despliegue

<img width="617" height="688" alt="image" src="https://github.com/user-attachments/assets/7fb92d03-f420-4941-b807-b0b118d1d920" />

---

### Nivel 3 – Componentes

Dentro del backend se identifican:

- Controladores  
- Servicios  
- Repositorios  

Cada uno con responsabilidades específicas dentro de la arquitectura.

_(Insertar diagrama de componentes)_

---

## 6. Diagrama de Clases con Patrón de Diseño

### Patrón Aplicado

**Patrón MVC (Modelo-Vista-Controlador)**

---

### Justificación

El patrón MVC permite separar la lógica de negocio, la interfaz de usuario y el control de flujo, facilitando el mantenimiento, escalabilidad y organización del código.

- Modelo: Representa las entidades (Tarea, Usuario)  
- Vista: Interfaz de usuario  
- Controlador: Maneja las solicitudes  

_(Insertar diagrama de clases actualizado)_

---

## 7. Aplicación de GRASP

| Principio | Aplicación en el Proyecto |
|----------|--------------------------|
| Controller | Controladores gestionan las solicitudes del usuario |
| Creator | Las clases crean instancias de objetos que utilizan |
| Information Expert | Cada clase maneja su propia información |
| Low Coupling | Se minimiza la dependencia entre clases |
| High Cohesion | Cada clase tiene responsabilidades claras |

---

## 8. Uso de Código Limpio

### Evidencias

- Uso de nombres significativos en variables y métodos  
- Métodos pequeños y enfocados  
- Eliminación de código duplicado  
- Refactorización de estructuras complejas  

Ejemplo:

```java
public void crearTarea(String nombre, String descripcion) {
    Tarea tarea = new Tarea(nombre, descripcion);
    tareaRepository.guardar(tarea);
}
```

# Clean Architecture & DDD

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
