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
<img width="1457" height="1705" alt="image" src="https://github.com/user-attachments/assets/a1301ee7-8810-47e5-bce5-a3c5a87d23eb" />

### HU-02: Inicio de sesión
<img width="1095" height="1066" alt="image" src="https://github.com/user-attachments/assets/e9bed7d4-8c4c-4a59-8d35-61cd73d43d11" />

### HU-03: Crear grupo familiar
<img width="630" height="1311" alt="image" src="https://github.com/user-attachments/assets/02d2dd1f-fc17-44ee-a089-6100c72fbba5" />

### HU-12: Actualizar estado de una tarea.
<img width="855" height="1012" alt="UML Actividades HU12" src="https://github.com/user-attachments/assets/478e0df9-69c5-4d25-91ca-e939c249d644" />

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

El sistema interactúa principalmente con:
- Usuario final
- Navegador web

Describe el sistema como una aplicación web para gestión de tareas del hogar.

_(Insertar diagrama de contexto)_

---

### Nivel 2 – Contenedores

El sistema se divide en:

- **Frontend:** Interfaz de usuario  
- **Backend:** Lógica de negocio  
- **Base de Datos:** Almacenamiento de información  

_(Insertar diagrama de contenedores)_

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