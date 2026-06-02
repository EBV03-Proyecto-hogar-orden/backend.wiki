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

---

## 3. Diagramas de Secuencias

> Un diagrama por cada Historia de Usuario del Sprint 3.

### HU-XX: [Nombre de la Historia de Usuario]
<!-- Reemplazar con imagen del diagrama -->
![Diagrama de Secuencia HU-XX](URL_IMAGEN_HU_XX)

### HU-XX: [Nombre de la Historia de Usuario]
![Diagrama de Secuencia HU-XX](URL_IMAGEN_HU_XX)

### HU-XX: [Nombre de la Historia de Usuario]
![Diagrama de Secuencia HU-XX](URL_IMAGEN_HU_XX)

<!-- Agregar un bloque por cada HU del sprint -->

---

## 4. Máquina de Estados

> Modelado del comportamiento dinámico de al menos un objeto de interés del sistema.

### Objeto: [Nombre del Objeto — ej. Tarea, Grupo Familiar, Notificación]

![Máquina de Estados - Nombre del Objeto](URL_IMAGEN_MAQUINA_ESTADOS)

**Descripción de estados y transiciones:**

| Estado | Descripción | Transición de Entrada | Transición de Salida |
|--------|-------------|----------------------|----------------------|
| `Pendiente` | La tarea ha sido creada pero no iniciada | Creación de tarea | Asignación / Inicio |
| `En Progreso` | La tarea está siendo ejecutada | Inicio por usuario | Completar / Cancelar |
| `Completada` | La tarea fue finalizada exitosamente | Marcar como completa | — |
| `Cancelada` | La tarea fue descartada antes de completarse | Cancelación por usuario | — |

<!-- Ajustar estados y transiciones según el objeto elegido -->

---

## 5. Casos de Prueba

> Cada Historia de Usuario del Sprint 3 cuenta con mínimo 3 casos de prueba diseñados y ejecutados, con su respectiva evidencia.

---

### HU-XX: [Nombre de la Historia de Usuario]

**Enlace a la HU:** [Ver en Azure DevOps](URL_HU_XX)

#### CP-XX-01: [Nombre del Caso de Prueba]

| Campo | Detalle |
|-------|---------|
| **ID** | CP-XX-01 |
| **Historia de Usuario** | HU-XX |
| **Descripción** | [Qué se está probando] |
| **Precondiciones** | [Estado inicial del sistema] |
| **Pasos** | 1. [Paso 1] <br> 2. [Paso 2] <br> 3. [Paso 3] |
| **Resultado Esperado*