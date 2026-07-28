# Resiliencia y routing

## Índice

- Clasificación de fallos
- Reintentos y circuit breaker
- Idempotencia
- Compensaciones
- Timeouts y progreso
- Fallback
- Versionado y recuperación

## Clasificación de fallos

| Clase | Ejemplos | Acción |
|---|---|---|
| Transitorio | timeout, red, 429, 5xx temporal | reintento limitado |
| Cuota/capacidad | contexto, rate limit prolongado, proveedor caído | ruta/modelo alterno |
| Validación | esquema inválido, criterio incumplido | corregir entrada/salida; no reintento ciego |
| Lógica | contradicción, algoritmo incorrecto | diagnosticar y replanificar |
| Autorización | permiso, credencial ausente | detener; pedir intervención segura |
| Permanente | recurso inexistente, política bloqueante | fallar explícitamente o cambiar plan |

Conserva error original, intento, ruta usada y decisión. No conviertas una falla permanente en bucle de reintentos.

## Reintentos y circuit breaker

Política base adaptable:

```text
intentos máximos: 3
backoff: exponencial
jitter: sí
límite por intento: explícito
condición de reintento: solo transitorios
```

Abre circuito tras fallos repetidos del mismo proveedor o actividad. Durante enfriamiento, usa fallback o detén la rama. Cierra primero en modo de prueba antes de restaurar tráfico normal. Evita tormentas de reintentos entre agentes.

## Idempotencia

Toda actividad con efectos externos puede repetirse tras pérdida de respuesta. Usa una o más técnicas:

- clave de idempotencia derivada de workflow+nodo+versión;
- consulta previa de resultado registrado;
- upsert o restricción única;
- escritura atómica/compare-and-set;
- archivo temporal + rename atómico;
- registro de solicitudes procesadas.

Distingue “no se ejecutó” de “se ejecutó pero no llegó confirmación”.

## Compensaciones

Usa saga cuando no exista transacción atómica:

1. define compensación idempotente;
2. regístrala antes del efecto;
3. ejecuta actividad;
4. al abortar, compensa efectos confirmados en orden LIFO;
5. si una compensación falla, conserva estado `compensación pendiente` y escala.

No llames “rollback” a una acción que no restaura completamente el estado. Documenta efectos irreversibles y exige gate humano previo.

## Timeouts y progreso

Define timeout en cada operación externa y también un deadline global. El timeout local debe dejar margen para validación y compensación.

Para trabajos largos, emite heartbeat con:

- nodo y fase;
- porcentaje o unidad completada;
- último artefacto válido;
- próximo punto seguro de reanudación;
- timestamp del host si está disponible.

La ausencia de heartbeat permite detectar bloqueo, no implica automáticamente que el efecto no ocurrió.

## Fallback

Orden recomendado:

1. mismo ejecutor, reintento seguro;
2. mismo modelo/proveedor, ruta alternativa;
3. modelo equivalente de otro proveedor;
4. modelo más fuerte o ejecución secuencial;
5. herramienta o procedimiento manual;
6. intervención humana.

Antes de cambiar ruta, verifica compatibilidad de herramientas, contexto, formato, privacidad y coste. No envíes datos sensibles a un proveedor nuevo sin autorización/política aplicable.

## Versionado y recuperación

Versiona planes persistentes cuando cambie estructura, contrato o semántica. Guarda:

```text
workflow_id
plan_version
node_id
attempt
input_hash
output_reference
status
executor
started_at/completed_at
error
compensation_status
```

Al reanudar:

1. carga último checkpoint;
2. verifica artefactos y hashes, no confíes solo en estado declarado;
3. identifica nodos completos, reintentables y huérfanos;
4. conserva semántica de la versión iniciada o migra explícitamente;
5. continúa desde el primer nodo no validado.
