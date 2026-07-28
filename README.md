# ai-workflow-orchestration-optimization

Skill portable para descubrir, coordinar y optimizar dinámicamente capacidades de IA en flujos agénticos complejos.

Este repositorio es la **fuente canónica versionada**. La skill mantiene un núcleo neutral respecto al host y utiliza adaptadores opcionales para IDEs, proveedores, MCP, A2A y gateways multiproveedor.

## Capacidades

- Planificación explícita mediante DAG y contratos verificables.
- Descubrimiento y composición mínima de skills, herramientas y subagentes.
- Selección de topología, concurrencia y modelo según dependencia, riesgo y coste.
- Control de contexto mediante presupuestos, poda y checkpoints.
- Recuperación con idempotencia, retries limitados, fallbacks y compensaciones.
- Autonomía graduada por riesgo, gates humanos, observabilidad y cierre auditable.
- Prevención de la sobreorquestación en tareas directas y de bajo riesgo.

## Instalación

Clona o descarga el repositorio y copia su contenido completo al catálogo de skills soportado por tu host, conservando la estructura relativa. Ubicación global habitual:

```text
~/.agents/skills/ai-workflow-orchestration-optimization/
```

Ejemplo en PowerShell:

```powershell
$source = "."
$target = Join-Path $HOME ".agents\skills\ai-workflow-orchestration-optimization"
New-Item -ItemType Directory -Path $target -Force | Out-Null
Copy-Item -Path "$source\*" -Destination $target -Recurse -Force
```

La skill no depende de proyectos, rutas absolutas, un IDE, proveedor de modelos, gateway o protocolo específico.

## Contenido

- `SKILL.md`: núcleo operativo y criterios de activación.
- `references/dynamic-skill-integration.md`: descubrimiento, ranking, contratos y composición.
- `references/context-performance.md`: presupuestos, poda, checkpoints y routing de modelos.
- `references/resilience-routing.md`: fallos, reintentos, idempotencia, compensación y fallback.
- `references/safety-quality-observability.md`: autonomía por riesgo, gates, revisión y métricas.
- `assets/orchestration-plan-template.md`: plantilla portable de plan/DAG.
- `evals/evals.json`: casos de evaluación funcional y anti-sobreorquestación.

## Uso

El host debe cargar el frontmatter de `SKILL.md` para decidir cuándo activar la skill. Al activarse, el agente lee el cuerpo y abre referencias o assets solo cuando los necesita, siguiendo divulgación progresiva.

Para flujos de tres o más nodos, puede utilizarse `assets/orchestration-plan-template.md` como contrato de ejecución. Los casos de `evals/evals.json` permiten comprobar coordinación compleja, recuperación de sesiones degradadas y rechazo de sobreorquestación.

## Desarrollo y actualización

1. Modifica primero este repositorio canónico.
2. Mantén `SKILL.md` por debajo de 200 líneas.
3. Valida frontmatter, JSON, enlaces relativos, portabilidad y evaluaciones.
4. Sincroniza el directorio completo con el catálogo global del host.
5. Confirma que ninguna referencia contiene rutas o dependencias locales.

## Origen conceptual

Sintetiza principios de arquitectura de IA en IDE, ingeniería de contexto y optimización de flujos agénticos. Adapta principios generales de workflows durables —separación orquestación/actividad, determinismo, idempotencia, saga, fan-out/fan-in, timeouts y recuperación— sin duplicar ni reemplazar skills especializadas en Temporal u otros motores.

## Licencia

Distribuido bajo la [licencia MIT](LICENSE).
