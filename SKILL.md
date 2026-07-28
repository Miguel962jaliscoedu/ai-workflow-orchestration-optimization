---
name: ai-workflow-orchestration-optimization
description: Orquesta y optimiza trabajos complejos de IA mediante planificación en DAG, descubrimiento y composición dinámica de skills, delegación a subagentes, control de contexto, routing de modelos, resiliencia y gates humanos. Usar ante tareas multietapa, coordinación de varias skills o agentes, flujos largos, alto coste/latencia, dependencias entre entregables, recuperación ante fallos o necesidad de auditar calidad; usar aunque el usuario no mencione explícitamente "orquestación". No usar para consultas triviales de un solo paso.
---

# AI Workflow Orchestration Optimization

Coordina capacidades existentes como componentes. Mantén un coordinador delgado: decide, delega, verifica y sintetiza; no reemplaza la especialización de las skills invocadas.

## Límites

- Empieza con un agente. Escala solo por independencia real, especialización necesaria o límite demostrado.
- Separa **orquestación** (decisiones, estado, dependencias) de **actividades** (herramientas, archivos, red, APIs y efectos externos).
- Conserva la lógica del plan reproducible. Aísla resultados no deterministas en actividades registradas.
- No dupliques skills de dominio. Si existe `workflow-orchestration-patterns`, úsala para Temporal y workflows distribuidos durables; esta skill gobierna la metaorquestación agéntica.
- Aplica reglas en orden: plataforma/usuario → proyecto → modo o tarea → skill. La regla más específica compatible prevalece.

## Flujo operativo

Copia y actualiza este estado durante la ejecución:

```text
Objetivo:
Criterios de terminado:
Riesgo: bajo | medio | alto | crítico
Presupuesto: tiempo | tokens/coste | concurrencia
DAG: tarea -> dependencias -> skill/agente -> salida -> estado
Decisiones y supuestos:
Checkpoint actual:
```

### 1. Enmarcar

1. Extrae objetivo, entregables, restricciones y criterios verificables.
2. Inspecciona contexto disponible antes de preguntar. Pregunta solo ambigüedades que cambien el diseño.
3. Reduce el trabajo a primitivos: leer, decidir, transformar, validar, publicar.
4. No orquestes de más: si una ejecución directa y segura basta, úsala.

### 2. Descubrir capacidades

1. Consulta primero el catálogo de skills expuesto por el host.
2. Si no existe, busca manifiestos o directorios convencionales del proyecto y usuario sin recorrer indiscriminadamente todo el sistema.
3. Lee primero metadatos (`name`, `description`, compatibilidad). Abre cuerpos y referencias solo para candidatas.
4. Selecciona la composición mínima que cubra el objetivo. Prefiere skill existente sobre instrucciones improvisadas.
5. Si no hay skill adecuada, usa herramientas nativas; no instales ni generes dependencias sin consentimiento.

Consulta [dynamic-skill-integration.md](references/dynamic-skill-integration.md) para ranking, contratos y conflictos.

### 3. Diseñar el DAG

Para cada nodo define:

- propósito único;
- entradas mínimas y procedencia;
- salida y criterio de aceptación;
- dependencias;
- ejecutor: skill, subagente o herramienta;
- efectos externos, idempotencia y compensación;
- timeout, reintentos y fallback;
- nivel de riesgo.

Ejecuta en paralelo solo nodos sin dependencia de datos, sin archivos/estado compartido y sin orden semántico. Usa fan-in para validar y consolidar resultados. Utiliza la plantilla en [orchestration-plan-template.md](assets/orchestration-plan-template.md) cuando el flujo tenga tres o más nodos.

### 4. Elegir topología y recursos

- **Directa**: tarea corta y cohesionada.
- **Coordinador + especialista**: dominio específico o aislamiento de contexto.
- **Fan-out/fan-in**: subtareas independientes con agregación explícita.
- **Pipeline**: salidas encadenadas y contratos estables.
- **Crítico/adversario**: una pista produce; otra cuestiona con criterios independientes.

Asigna el modelo menos costoso que cumpla calidad: ligero para extracción/clasificación; medio para implementación rutinaria; fuerte para arquitectura, ambigüedad, síntesis crítica o recuperación. No cambies de modelo si el coste de transferencia supera el ahorro esperado.

### 5. Ejecutar y controlar contexto

1. Envía a cada ejecutor solo objetivo local, entradas necesarias, restricciones y formato de salida.
2. Mantén código, rutas, JSON, regex, URLs, IDs y mensajes de error literalmente intactos al resumir.
3. Registra estado al terminar cada nodo; no esperes para actualizar varios a la vez.
4. Tras hitos, crea checkpoint: hechos, decisiones, artefactos, pendientes, riesgos y siguiente nodo.
5. Poda conversación redundante; conserva fuentes de verdad mediante referencias, no copias extensas.

Consulta [context-performance.md](references/context-performance.md) para presupuestos, poda y señales de degradación.

### 6. Recuperar y replanificar

- Clasifica fallos: transitorio, cuota/capacidad, validación, lógica, autorización o permanente.
- Reintenta solo transitorios con backoff, jitter y límite. Nunca ocultes el último error.
- Haz actividades idempotentes mediante claves, comprobación previa o escrituras atómicas.
- Para efectos reversibles, registra compensación antes de ejecutar y revierte en orden LIFO.
- Usa heartbeat/progreso en tareas largas y timeout en toda operación externa.
- Ante desviación de alcance, nueva dependencia o fallos repetidos, detén la rama y rediseña el DAG.

Consulta [resilience-routing.md](references/resilience-routing.md) para políticas concretas.

### 7. Verificar y cerrar

1. Valida cada salida contra su contrato antes de desbloquear dependientes.
2. Ejecuta pruebas deterministas cuando existan; usa revisión adversaria para decisiones importantes.
3. Solicita aprobación antes de producción, borrados, migraciones irreversibles, secretos, permisos, gasto significativo o comunicaciones externas.
4. Realiza fan-in: resuelve contradicciones por evidencia y autoridad de fuente; no por mayoría.
5. Reporta entregables, validaciones, decisiones, riesgos residuales y próximos pasos. Persiste solo memoria resumida útil y no sensible.

Consulta [safety-quality-observability.md](references/safety-quality-observability.md) para gates, métricas y auditoría.

## Interoperabilidad

Trata MCP como integración vertical agente↔herramientas/datos y A2A como coordinación horizontal agente↔agente. Usa adaptadores del host cuando existan, sin convertirlos en dependencia. Gateways multiproveedor pueden aportar routing, fallback y circuit breakers, pero el flujo debe conservar una ruta funcional sin proveedor específico.

## Resultado mínimo

Entrega siempre:

1. estado final de cada nodo;
2. artefactos creados o modificados;
3. validaciones ejecutadas y evidencia;
4. fallos, reintentos, fallbacks o compensaciones;
5. consumo observado o estimado de tiempo/tokens/coste cuando sea relevante;
6. riesgos residuales y aprobaciones pendientes.
