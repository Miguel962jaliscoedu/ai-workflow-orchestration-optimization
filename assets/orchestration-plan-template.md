# Plan de orquestación

## 1. Encargo

- **Objetivo:**
- **Entregables:**
- **Criterios de terminado:**
- **Fuera de alcance:**
- **Supuestos por confirmar:**

## 2. Restricciones y presupuesto

- **Reglas superiores/proyecto:**
- **Tiempo/deadline:**
- **Tokens/coste:**
- **Concurrencia máxima:**
- **Riesgo global:** bajo | medio | alto | crítico
- **Gate humano requerido:**

## 3. Skills y ejecutores seleccionados

| Capacidad | Skill/agente/herramienta | Motivo | Compatibilidad | Riesgo |
|---|---|---|---|---|
| | | | | |

## 4. DAG

| ID | Propósito único | Dependencias | Entradas | Salida/aceptación | Ejecutor | Efectos/idempotencia | Timeout/reintento/fallback | Estado |
|---|---|---|---|---|---|---|---|---|
| N1 | | — | | | | | | pendiente |

```mermaid
flowchart LR
  N1[Descubrir] --> N2[Ejecutar]
  N2 --> N3[Validar]
```

## 5. Plan de contexto

- **Fuente de verdad:**
- **Contexto mínimo por nodo:**
- **Datos que deben preservarse literalmente:**
- **Frecuencia de checkpoints:**
- **Memoria permitida/prohibida:**

## 6. Resiliencia

- **Clases de fallo previstas:**
- **Claves de idempotencia:**
- **Compensaciones registradas:**
- **Heartbeats:**
- **Condición de circuit breaker:**
- **Ruta de recuperación:**

## 7. Calidad y cierre

- **Pruebas deterministas:**
- **Revisión adversaria:**
- **Criterio de fan-in:**
- **Métricas:**
- **Aprobaciones:**
- **Formato del informe final:**

## Checkpoint

- **Hechos verificados:**
- **Decisiones y porqué:**
- **Artefactos/rutas:**
- **Validaciones:**
- **Pendientes/bloqueos:**
- **Próximo nodo:**
