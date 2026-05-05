# 🚀 SPRINT 1

---

## 1. Objetivo del Sprint

Desarrollar el incremento funcional inicial del sistema, enfocado en la implementación de la gestión básica de tareas, incluyendo la creación, visualización y almacenamiento de información, así como la estructura base del sistema.

---

## 2. Modelo Verbal

### 2.1 Descripción del Problema

En el entorno doméstico, la organización de tareas suele realizarse de manera informal, lo que genera incumplimientos, falta de seguimiento y desorden en la distribución de responsabilidades. Esto afecta la eficiencia y coordinación entre los integrantes del hogar.

---

### 2.2 Objetivo del Sistema

El sistema tiene como objetivo proporcionar una plataforma digital que permita gestionar tareas del hogar de forma estructurada, facilitando su creación, asignación y seguimiento.

---

### 2.3 Alcance

**Incluye:**
- Creación de tareas
- Visualización de tareas
- Almacenamiento de información básica
- Estructura inicial del sistema

**No incluye:**
- Notificaciones
- Integración con servicios externos
- Aplicaciones móviles

---

## 3. Story Mapping

### 3.1 Actividades del Usuario

| Actividad | Descripción |
|----------|------------|
| Crear tarea | Permite registrar una nueva tarea |
| Ver tareas | Visualizar lista de tareas |
| Editar tarea | Modificar información existente |
| Eliminar tarea | Remover tareas del sistema |

---

### 3.2 Historias Asociadas

_(Se recomienda insertar imagen del Story Map o tabla detallada)_

---

## 4. Historias de Usuario

### HU-01 – Crear tarea  
### HU-02 – Visualizar tareas  
### HU-03 – Editar tarea  
### HU-04 – Eliminar tarea  

---

#### Criterios de Aceptación

**HU-01 – Crear tarea**
- El usuario puede ingresar nombre y descripción
- La tarea se guarda correctamente
- Se muestra en la lista

**HU-02 – Visualizar tareas**
- Se listan todas las tareas
- Se visualiza información básica

**HU-03 – Editar tarea**
- Se puede modificar la información
- Los cambios se guardan correctamente

**HU-04 – Eliminar tarea**
- Se puede eliminar una tarea
- La tarea desaparece de la lista

---

## 5. Mockups

### 5.1 Descripción de Interfaces

| Pantalla | Descripción |
|----------|------------|
| Lista de tareas | Muestra todas las tareas registradas |
| Crear tarea | Formulario para ingresar nueva tarea |
| Editar tarea | Permite modificar datos existentes |

_(Insertar imágenes o enlaces a prototipos como Figma)_

---

## 6. Modelo de Dominio

### 6.1 Descripción Conceptual

El sistema se compone principalmente de las siguientes entidades:

- **Usuario:** Representa a la persona que interactúa con el sistema  
- **Tarea:** Contiene información como nombre, descripción y estado  
- **Estado:** Indica si la tarea está pendiente o completada  

Las relaciones principales se establecen entre Usuario y Tarea, donde un usuario puede tener múltiples tareas.

_(Insertar diagrama de dominio)_

---

## 7. Diagrama de Clases (Inicial)

<img width="949" height="1231" alt="image" src="https://github.com/user-attachments/assets/b37cafc2-aff6-40be-a199-d71f0bb3ad69" />


### 7.1 Justificación del Diseño

El diseño inicial se basa en una estructura simple orientada a objetos, donde la clase principal es **Tarea**, encargada de encapsular los atributos y comportamientos relacionados con la gestión de tareas.

Se priorizó:
- Bajo acoplamiento
- Alta cohesión
- Facilidad de extensión

_(Insertar diagrama de clases)_

---

## 8. BPMN

### 8.1 Proceso Modelado

El proceso modelado corresponde a la gestión de tareas, iniciando con la creación de una tarea por parte del usuario, seguido de su almacenamiento en el sistema y finalizando con su visualización o modificación.

Flujo:
1. Usuario crea tarea  
2. Sistema valida datos  
3. Sistema guarda tarea  
4. Usuario visualiza o edita tarea  

_(Insertar diagrama BPMN)_

---

## 9. Conclusiones del Sprint

- Se logró implementar la funcionalidad base del sistema  
- Se definió la estructura inicial del dominio  
- Se establecieron las bases para futuras ampliaciones  

---

## 10. Evidencias

- Issues del Sprint: _(insertar enlaces)_  
- Milestone: _(insertar enlace)_  
- Commits: _(insertar enlaces)_  

---