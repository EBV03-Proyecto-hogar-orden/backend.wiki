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
<img width="790" height="1591" alt="DiagramasUMLHogarEnOrden-US-01 drawio" src="https://github.com/user-attachments/assets/b054ed11-7e24-4fc5-b0e5-c3ade7a5c3e9" />

### HU-02: Inicio de sesión
<img width="1032" height="991" alt="DiagramasUMLHogarEnOrden-US-02 drawio" src="https://github.com/user-attachments/assets/f749f158-64ba-4235-b1f5-1e6426e50478" />

### HU-06: Crear grupo familiar
<img width="601" height="941" alt="DiagramasUMLHogarEnOrden-US-06 drawio" src="https://github.com/user-attachments/assets/e26e4ecf-3694-4fa2-b28a-d5ffcbd243fa" />

### HU-12: Actualizar estado de una tarea.
<img width="642" height="1361" alt="DiagramasUMLHogarEnOrden-US-12 drawio" src="https://github.com/user-attachments/assets/415ac127-539c-4f50-80d7-5eec14a77af2" />

---

## 4. Modelo C4

### Nivel 1 – Contexto

<img width="501" height="362" alt="C4HogarEnOrden-Contexto drawio" src="https://github.com/user-attachments/assets/68c67307-2210-4a65-ba52-740a800f084a" />

### Nivel 2 - Contenedor

<img width="685" height="862" alt="C4HogarEnOrden-Contenedor drawio" src="https://github.com/user-attachments/assets/dd18baf6-b3cd-4a97-8342-102d2caa4b17" />

### Nivel 3 - Componente

<img width="841" height="1281" alt="C4HogarEnOrden-Componente drawio" src="https://github.com/user-attachments/assets/20c806d7-208e-479c-baeb-878b840d3f69" />

---

## 5. Diagrama de Clases

<img width="951" height="1324" alt="DiagramasUMLHogarEnOrden-Clases drawio" src="https://github.com/user-attachments/assets/cb3a45eb-450e-4b72-ae70-b022ec9fb5e5" />


---

## 6. Diagrama de despliegue

<img width="1981" height="500" alt="DiagramasUMLHogarEnOrden-Despliegue drawio" src="https://github.com/user-attachments/assets/dd3fafe9-e077-4119-bff1-8efe4e4ed481" />

---

## 7. Diagrama BPMN

<img width="583" height="397" alt="DiagramasUMLHogarEnOrden-BMPN drawio" src="https://github.com/user-attachments/assets/515b7c05-836f-4280-87b1-83bde4c88a2c" />

---
## 8.Diagrama de componentes

<img width="1021" height="492" alt="DiagramasUMLHogarEnOrden-Componentes drawio" src="https://github.com/user-attachments/assets/04540cfd-faaf-4a72-820e-cfdfb111f5a1" />

---
## 9. Aplicación de GRASP

| Principio | Aplicación en el Proyecto |
|----------|--------------------------|
| Controller | Controladores gestionan las solicitudes del usuario |
| Creator | Las clases crean instancias de objetos que utilizan |
| Information Expert | Cada clase maneja su propia información |
| Low Coupling | Se minimiza la dependencia entre clases |
| High Cohesion | Cada clase tiene responsabilidades claras |

---

## 10. Uso de Código Limpio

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

## 11. Clean Architecture & DDD

Este proyecto utiliza una arquitectura basada en capas (Clean Architecture) combinada con conceptos de Diseño Orientado al Dominio (DDD). El objetivo principal es el desacoplamiento de la lógica de negocio de los detalles técnicos (frameworks, bases de datos, interfaces).

### 11.1. Las Capas de la Arquitectura

El código se organiza en círculos concéntricos donde la dependencia siempre va hacia el interior.

#### Capa de Dominio (`src/domain`)
Es el corazón del sistema. Contiene las reglas de negocio que no cambian aunque cambie la tecnología.
- **Entities:** Modelos de datos puros (clases de Python).
- **Services:** Lógica de negocio que coordina las entidades.
- **Schemas / DTOs:** Objetos simples para transferir datos entre capas.
- **Exceptions:** Errores específicos del negocio (ej. `UserAlreadyExists`).

#### Capa de Interfaces (`src/interfaces`)
Es el punto de entrada a la aplicación. Su única misión es recibir peticiones y devolver respuestas.
- **Serializers (DRF):** Traducen JSON a objetos del sistema y viceversa.
- **Views:** Controladores que reciben el HTTP Request y llaman a los servicios del dominio.

#### Capa de Infraestructura (`src/infraestructure`)
Contiene los detalles de implementación y herramientas externas.
- **Persistence (Models):** Definición de tablas en la base de datos (Django ORM).
- **Repositories:** Implementaciones concretas para guardar y recuperar datos (ej. `DjangoUserRepository`).
- **External Services:** Conexiones con APIs de terceros, sistemas de correo, etc.

---

### 11.2. Flujo de Datos (Data Flow)

Para mantener el orden, los datos siguen este camino estricto:

1. **Request:** El Frontend (React) envía un JSON al Backend.
2. **Adapter:** El `Serializer` valida el JSON y lo transforma en un `DTO`.
3. **Business Logic:** El `Serializer` llama a un `Domain Service` pasando el `DTO`.
4. **Persistence:** El `Domain Service` usa una interfaz de `Repository` para guardar los datos.
5. **Response:** El resultado vuelve al `Serializer` que lo transforma en el JSON final para el Frontend.

---

### 10.1. Principios SOLID Aplicados


#### 1. **S** - Single Responsibility Principle (Responsabilidad Única)
**Concepto:** Una clase o módulo debe tener una única razón para cambiar.

- **Ejemplo en Código:** Modelo `UserSecurity` (`src/infraestructure/persistence/models/user_security.py`).
- **Aplicación:** Se separó la lógica de seguridad (bloqueos, intentos fallidos) del modelo `User` principal. El modelo `User` gestiona la identidad, mientras que `UserSecurity` gestiona exclusivamente el estado de protección de la cuenta.

<img width="335" height="132" alt="image" src="https://github.com/user-attachments/assets/a93412c7-86ab-49ef-bb09-a19dafe50346" />

#### 2. **O** - Open/Closed Principle (Abierto/Cerrado)
**Concepto:** Las entidades de software deben estar abiertas para su extensión, pero cerradas para su modificación.

- **Ejemplo en Código:** Arquitectura de carpetas por `features` en el Frontend.
- **Aplicación:** La estructura permite añadir nuevos módulos (ej. `profile`, `reports`) simplemente creando nuevas carpetas en `src/features/`. No es necesario modificar el código de autenticación existente para extender la funcionalidad de la aplicación.

<img width="207" height="140" alt="image" src="https://github.com/user-attachments/assets/e54fd13a-9ca5-4f1f-bcbf-c08037f69109" />


#### 3. **L** - Liskov Substitution Principle (Sustitución de Liskov)
**Concepto:** Los objetos de una subclase deben poder reemplazar a los objetos de la superclase sin alterar la corrección del programa.

- **Ejemplo en Código:** Implementación de Repositorios (ej. `DjangoUserRepository`).
- **Aplicación:** El sistema está diseñado para interactuar con interfaces de persistencia. Si se creara una implementación para MongoDB que cumpla con el contrato del repositorio, podría sustituir a la de Django sin que los servicios de dominio noten el cambio.

<img width="604" height="370" alt="image" src="https://github.com/user-attachments/assets/0254229b-052d-4110-a711-9e30b6a99e41" />

#### 4. **I** - Interface Segregation Principle (Segregación de Interfaces)
**Concepto:** Los clientes no deben estar obligados a depender de interfaces que no utilizan.

- **Ejemplo en Código:** Uso de DTOs como `UserCreateDTO` (`src/domain/users/schemas.py`).
- **Aplicación:** Los servicios de dominio reciben objetos de datos específicos (DTOs) en lugar de recibir el objeto `Request` de Django o el modelo de base de datos completo. Esto asegura que cada capa solo maneje los datos mínimos necesarios para su función.

<img width="557" height="78" alt="image" src="https://github.com/user-attachments/assets/3fd65155-85c9-4264-a859-2c7b7ad010b7" />

#### 5. **D** - Dependency Inversion Principle (Inversión de Dependencias)
**Concepto:** Las dependencias deben ser sobre abstracciones, no sobre implementaciones concretas.

- **Ejemplo en Código:** Inyección del repositorio en los servicios de dominio (`src/domain/users/services.py`).
- **Aplicación:** La lógica de alto nivel (creación de usuario) no depende directamente de Django ORM. Depende de una abstracción de repositorio que se le pasa como argumento, permitiendo que la lógica de negocio sea independiente de la tecnología de base de datos elegida.

<img width="377" height="32" alt="image" src="https://github.com/user-attachments/assets/2a8d37dd-fa3d-4d9e-b6c3-5cd19c402a57" />

---

## 12.🔗 Enlaces Importantes del Proyecto

Para facilitar la navegación y evaluación de los artefactos del Sprint 2, se presentan los accesos directos a las plataformas de diseño, gestión y documentación:

| Recurso | Descripción | Enlace |
| :--- | :--- | :--- |
| 🎨 **Figma** | Prototipo de alta fidelidad y Mockups (UI/UX) | [Acceder a Figma](https://www.figma.com/make/JbmjatinsHCJjIPjuTCD0E/Interfaz-para-Hogar-en-orden?t=RoZNT3MOM04SCFpW-1) |
| 🚀 **Azure DevOps** | Gestión del Backlog, Sprints y HU priorizadas | [Tablero Azure DevOps](https://dev.azure.com/AyDS2/Hogar%20en%20orden) |
| 📄 **Documento de Alcance** | Definición detallada | [Ver Documento](https://docs.google.com/document/d/1MXNdpQWBNu3XwhmxinkondD6DMvG6b0GxPYAF7jViuo/edit?usp=sharing) |
| ✅ **US Completas - Sprint 2** | Detalle de las Historias de Usuario finalizadas en este ciclo | [Ver US Sprint 2](https://drive.google.com/file/d/1CrNAXW2puw-Xi8xWv6d31aexHlCTYcPu/view?usp=sharing) |
| 📊 **Diagramas HogarEnOrden S2** | Repositorio central de diagramas UML, C4, BPMN y arquitectura | [Ver Diagramas](https://drive.google.com/file/d/1YkBIhL7wLrn02-Jgpud0xnNBfEnbBrzd/view?usp=sharing) |
| 🌐 **Aplicación Desplegada** | Acceso directo a la versión operativa del sistema (Demo) | [Ir a la App](https://frontend-mu-beige-27.vercel.app/) |
| 🎥 **Video de Sustentación** | Explicación de los avances en el proyecto | [Ver Video](https://drive.google.com/file/d/1fTHWXGaUSCsxTWZqdjmVwgexV6rXi7X1/view?usp=drive_link) |

---
