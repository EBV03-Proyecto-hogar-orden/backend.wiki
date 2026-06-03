# 🚀 SPRINT 3

---

## 1. Objetivo del Sprint

Consolidar la funcionalidad del sistema mediante la implementación de nuevas historias de usuario, la definición formal de comportamientos dinámicos a través de diagramas de secuencias y máquinas de estados, la validación del sistema mediante casos de prueba diseñados y ejecutados, y la aplicación de patrones de diseño que refuercen la arquitectura del proyecto.

---

## 2. Entrega 2 Corregida

### 2.1 Ajustes Realizados

- Corrección en los diagramas de actividades del Sprint 2
- Refinamiento del modelo C4 (niveles de contexto y contenedor)
- Mejora en la definición de clases y relaciones del dominio
- Ajustes en la aplicación de principios GRASP y SOLID

---

### 2.2 Justificación de Cambios

Los ajustes realizados responden a las observaciones recibidas en la retroalimentación del Sprint 2. Se corrigieron inconsistencias en los modelos de diseño y se mejoró la coherencia entre los diagramas y la implementación real del sistema, logrando una mayor alineación con los principios de Clean Architecture y DDD.

### 2.3 Diagrama de despliegue
<img width="3694" height="1084" alt="image" src="https://github.com/user-attachments/assets/b2563bee-cd32-445b-ab51-fc4b24f75a43" />

### 2.4 Diagrama de componentes
<img width="1645" height="1707" alt="image" src="https://github.com/user-attachments/assets/a63cc285-9816-4372-993b-437a7fd5d41f" />

### 2.5 Diagrama de clases
<img width="1493" height="1905" alt="image" src="https://github.com/user-attachments/assets/6a34144c-b29d-4be9-8d19-edcdc7f8a8ba" />


### 2.6 Diagrama BPMN
<img width="745" height="709" alt="BPMN" src="https://github.com/user-attachments/assets/888e035d-98c6-44a7-91ed-f0d38745e829" />


---

## 3. Diagramas de Secuencias

> Un diagrama por cada Historia de Usuario del Sprint 3.

### US-03: Cerrar sesion
<img width="758" height="1351" alt="SD-US-03" src="https://github.com/user-attachments/assets/405d7aa1-78b0-4150-aa97-c4fa80941024" />

### US-07: Invitar miembro al hogar
<img width="2098" height="1397" alt="SD-US-07" src="https://github.com/user-attachments/assets/59ff51d6-c760-4048-a631-9f5ff89cabe9" />

### US-09: Eliminar miembro del hogar
<img width="2616" height="1360" alt="SD-US-09" src="https://github.com/user-attachments/assets/f7bd4b4f-f377-4a10-862b-7c62d6478480" />

### US-17: Editar tarea existente
<img width="2243" height="1092" alt="SD-US-17" src="https://github.com/user-attachments/assets/3ac13de4-21d5-4a7b-bd66-d1bbaa8b9203" />

### US-18: Eliminar tareas
<img width="2027" height="1005" alt="SD-US-18" src="https://github.com/user-attachments/assets/2eecd754-c277-41fe-b383-336cbbb8e93d" />

### US-20: Ver historial de tareas completadas
<img width="1519" height="1244" alt="SD-US-20" src="https://github.com/user-attachments/assets/0bd70657-76c7-42cf-b08b-14ee46da74a6" />


---

## 4. Máquina de Estados

> Modelado del comportamiento dinámico de al menos un objeto de interés del sistema.

### Objeto: Tarea (task)
<img width="262" height="451" alt="SM-Task" src="https://github.com/user-attachments/assets/b2ceb3fc-e9e9-4ace-8772-132d7fad3881" />

**Descripción de estados y transiciones:**

| Estado | Descripción | Transición de Entrada | Transición de Salida |
|--------|-------------|----------------------|----------------------|
| `Pendiente` | La tarea ha sido creada pero no iniciada | Creación de tarea | Asignación / Inicio |
| `En Progreso` | La tarea está siendo ejecutada | Inicio por usuario | Completar / Cancelar |
| `Completada` | La tarea fue finalizada exitosamente | Marcar como completa | — |

---

## 5. Casos de Prueba

> Cada Historia de Usuario del Sprint 3 cuenta con mínimo 3 casos de prueba diseñados y ejecutados, con su respectiva evidencia, las cuales se encuentran disponible y están linkeadas a cada HU que se incluyó dentro del Sprint 3.
> La evidencia de la ejeución se encuentra dentro de la sección de attachments dentro de cada caso de prueba.
> Nota Importante ⚠️: Dado que el requerimiento era dejar el diseño de cada caso de prueba en formato Gherkin y Azure DevOps no soporta de manera nativa esta opción, se optó por dejar el detalle de cada caso de prueba dentro de un campo Step, se entiende que no es la manera correcta sin embargo las alternativas que buscamos no cumplian las expectativas de lo que se quería hacer.

### US-03: Cerrar sesion
https://dev.azure.com/AyDS2/Hogar%20en%20orden/_workitems/edit/30

### US-07: Invitar miembro al hogar
https://dev.azure.com/AyDS2/Hogar%20en%20orden/_workitems/edit/34

### US-09: Eliminar miembro del hogar
https://dev.azure.com/AyDS2/Hogar%20en%20orden/_workitems/edit/36

### US-17: Editar tarea existente
https://dev.azure.com/AyDS2/Hogar%20en%20orden/_workitems/edit/44

### US-18: Eliminar tareas
https://dev.azure.com/AyDS2/Hogar%20en%20orden/_workitems/edit/45

### US-20: Ver historial de tareas completadas
https://dev.azure.com/AyDS2/Hogar%20en%20orden/_workitems/edit/47
---

## 5 Evidencia del patron de diseño

Estructura de las carpetas
<img width="648" height="265" alt="image" src="https://github.com/user-attachments/assets/63d55902-ca4d-4be3-9a76-1038ef13a9e3" />

Dominio independiente a la tecnologia
<img width="893" height="126" alt="image" src="https://github.com/user-attachments/assets/4e3a5201-a485-4eb8-a8fa-4dc6803c422a" />

Contextos delimitados (Bounded Contexts)
El proyecto divide el dominio en tres contextos claramente separados, cada uno con su propio repositorio, servicios, esquemas y excepciones:

### *domain/tasks/ → todo lo relacionado con tareas
### *domain/home/ → todo lo relacionado con el grupo familiar
### *domain/users/ → todo lo relacionado con usuarios y autenticación