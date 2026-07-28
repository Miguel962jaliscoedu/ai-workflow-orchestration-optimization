# Seguridad, calidad y observabilidad

## Índice

- Autonomía basada en riesgo
- Gates humanos
- Revisión y fan-in
- Observabilidad
- Memoria y privacidad
- Cierre auditable

## Autonomía basada en riesgo

| Nivel | Ejemplos | Política |
|---|---|---|
| Bajo | lectura, análisis, plan, pruebas locales | ejecutar y registrar |
| Medio | cambios reversibles, generación de archivos, instalaciones aprobadas por política | ejecutar con validación y resumen |
| Alto | producción, datos reales, permisos, costes relevantes, comunicación externa | aprobación previa |
| Crítico | borrado irreversible, secretos, seguridad, migración destructiva, impacto legal/clínico/financiero | aprobación explícita, plan de reversión y verificación independiente |

Eleva nivel según el efecto máximo plausible, no según la facilidad técnica. Las reglas del usuario/proyecto pueden endurecer esta tabla.

## Gates humanos

Pide aprobación justo antes del efecto, mostrando:

1. acción exacta;
2. alcance y recursos afectados;
3. evidencia/previsualización;
4. riesgos y coste;
5. reversión o compensación;
6. alternativa sin efecto.

Nunca solicites secretos mediante canales visibles al modelo si el host ofrece entrada segura. No registres credenciales, tokens ni datos sensibles en checkpoints.

## Revisión y fan-in

Evita revisión complaciente mediante pistas independientes:

- **funcional**: cumple criterios y contratos;
- **límites**: casos extremos, fallos parciales, concurrencia;
- **no regresión**: pruebas y convenciones del proyecto;
- **seguridad/privacidad**: privilegios, datos y supply chain;
- **operacional**: recuperación, observabilidad y coste.

El revisor recibe criterios y artefactos, no la conclusión que debe confirmar. Separa productor y crítico cuando el riesgo lo justifique. En fan-in:

1. normaliza formatos;
2. detecta contradicciones;
3. exige evidencia citable;
4. prioriza fuente de verdad y pruebas;
5. registra resolución e incertidumbre;
6. bloquea cierre si falla un criterio obligatorio.

## Observabilidad

Registra eventos útiles, evitando volcados completos de prompts:

```text
workflow_id, plan_version, node_id, executor
skill/model/provider (si aplica)
start, end, duration, status
input/output references or hashes
attempts, retries, fallback
validation results
human approvals
estimated/observed tokens and cost
errors and compensation state
```

Usa IDs correlacionables entre herramientas, agentes y checkpoints. Distingue métricas observadas de estimadas. Redacta PII y secretos antes de persistir logs.

Alertas sugeridas:

- deadline o presupuesto superado;
- nodo sin heartbeat;
- reintentos agotados;
- circuito abierto;
- salida inválida repetida;
- compensación pendiente;
- gate humano esperando;
- crecimiento anómalo de tokens/retrabajo.

## Memoria y privacidad

Persistir solo conocimiento reutilizable:

- decisiones arquitectónicas verificadas;
- convenciones del repositorio;
- comandos de build/test confirmados;
- errores y soluciones reproducibles;
- estado resumido de trabajo inconcluso.

No persistir secretos, datos personales, contenido clínico/financiero identificable ni inferencias especulativas. Define alcance de memoria: sesión, repositorio o usuario. Actualiza o elimina hechos obsoletos.

## Cierre auditable

Formato mínimo:

```markdown
## Resultado
- Objetivo y estado:
- Nodos completados/omitidos/fallidos:
- Artefactos:
- Validaciones y evidencia:
- Reintentos/fallbacks/compensaciones:
- Tiempo/tokens/coste observado o estimado:
- Decisiones y aprobaciones:
- Riesgos residuales:
- Siguiente acción:
```

No declares éxito si las pruebas no se ejecutaron; indica “no validado” y motivo. No ocultes ramas canceladas que puedan afectar el resultado.
