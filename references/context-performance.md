# Contexto y rendimiento

## Índice

- Presupuesto inicial
- Paquete mínimo de contexto
- Poda y checkpoints
- Señales de degradación
- Routing de modelos
- Métricas

## Presupuesto inicial

Define límites antes de expandir el flujo:

```text
Tiempo objetivo:
Máximo de ramas concurrentes:
Presupuesto de tokens/coste:
Nivel mínimo de calidad:
Frecuencia de checkpoints:
Condición de parada:
```

No optimices una métrica aislada. Menos tokens puede causar retrabajo; más agentes puede reducir latencia y aumentar coste/errores de integración. Optimiza tiempo total hasta resultado validado.

## Paquete mínimo de contexto

Cada nodo recibe:

1. objetivo local;
2. criterio de aceptación;
3. entradas y fuentes de verdad;
4. restricciones y decisiones relevantes;
5. formato de salida;
6. límites de herramientas, archivos y riesgo.

Excluir conversación social, exploraciones fallidas ya resueltas, resultados ajenos y teoría que la skill especialista ya contiene.

Proteger literalmente durante síntesis:

- código y comandos;
- rutas, nombres de archivo y símbolos;
- JSON/YAML/XML y otros datos estructurados;
- expresiones regulares;
- URLs, hashes, IDs y versiones;
- errores y salidas diagnósticas relevantes.

## Poda y checkpoints

Crear checkpoint al cambiar de fase, completar un hito, antes de compactar o tras una decisión costosa.

Formato:

```markdown
## Checkpoint
- Objetivo vigente:
- Hechos verificados:
- Decisiones y porqué:
- Artefactos/rutas:
- Validaciones:
- Pendientes y dependencias:
- Riesgos/bloqueos:
- Próximo nodo:
```

Sustituye historia repetida por el checkpoint. Conserva enlaces a fuentes. No sintetices hechos inciertos como decisiones.

## Señales de degradación

Replanifica cuando observes:

- relectura repetida de los mismos archivos;
- instrucciones antiguas dominando requisitos recientes;
- pérdida de restricciones o nombres exactos;
- explicaciones crecientes sin progreso verificable;
- subagentes que rehacen trabajo;
- más coordinación que ejecución;
- tiempo o tokens por nodo en aumento;
- resultados contradictorios sin mecanismo de resolución.

Acciones, en orden:

1. detener nuevas ramas;
2. verificar fuente de verdad;
3. sintetizar checkpoint;
4. podar contexto irrelevante;
5. simplificar DAG;
6. fusionar o cancelar agentes redundantes;
7. cambiar modelo solo si persiste un límite de capacidad.

## Routing de modelos

Asigna por dificultad y riesgo:

| Trabajo | Perfil recomendado |
|---|---|
| Clasificar, extraer, reformatear | ligero/rápido |
| Búsqueda acotada, código rutinario, pruebas | medio |
| Arquitectura, ambigüedad, síntesis cruzada | fuerte |
| Revisión crítica o incidente complejo | fuerte e independiente |

Escalar modelo ante fallos de razonamiento, no ante errores transitorios de herramienta. Bajar modelo en tareas repetibles con contrato estricto. Un gateway puede elegir proveedor por calidad, latencia, coste o cuota; registra cambios que puedan afectar reproducibilidad.

## Métricas

Mide solo lo útil para decidir:

- latencia total y por ruta crítica;
- tokens/coste total y por nodo;
- número de invocaciones, reintentos y fallbacks;
- tiempo hasta primer artefacto verificable;
- tasa de aceptación al primer intento;
- retrabajo e integraciones fallidas;
- cobertura de criterios;
- intervención humana y motivo.

El objetivo es minimizar `coste + latencia + retrabajo + riesgo` sujeto a calidad requerida. Si no hay telemetría, estima y marca la estimación como tal.
