# Mapa de procesos: as-is / to-be

- **As-is**: cómo funciona hoy, tal cual se observa (incluidos los atajos y workarounds).
- **To-be**: cómo funcionaría con la mejora propuesta.

El valor está en **la comparación**: muestra qué se elimina, qué cambia y quién se ve impactado.

## Cómo armarlo

1. Definí **inicio y fin** del proceso (ej.: desde que llega la orden de producción hasta que se despacha el lote).
2. Listá los **roles** que participan (cada uno es una fila o "carril").
3. Dibujá los pasos en orden, un verbo por paso ("Cargar orden", "Verificar plancha").
4. Marcá **decisiones** (¿cumple? sí / no).
5. Anotá en cada paso: sistema o herramienta usada, tiempo, y problemas.
6. Validá el as-is con las personas que hacen el trabajo, no solo con supervisión.
7. Recién entonces diseñá el to-be.

## Plantilla en tabla (as-is)

| # | Rol | Paso | Herramienta / sistema | Tiempo típico | Dolor o desperdicio | Evidencia (entrevista / dato) |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |

**Tipos de desperdicio para buscar:** esperas, retrabajo, descartes (scrap), transporte innecesario, doble carga de datos, aprobaciones que frenan, búsqueda de información, sobreproducción, sobreprocesamiento.

## Plantilla en tabla (to-be)

| # | Rol | Paso nuevo o modificado | Qué cambia vs. as-is | Beneficio esperado | Riesgo / requisito |
|---|---|---|---|---|---|
| 1 | | | | | |

## Diagrama en Mermaid (se ve directo en GitHub)

```mermaid
flowchart LR
  subgraph AS-IS
    A1[Llega la orden en papel] --> A2[Operario carga datos en planilla]
    A2 --> A3{¿Los datos están completos?}
    A3 -- No --> A4[Llama a supervisión]
    A4 --> A2
    A3 -- Sí --> A5[Arranca la máquina]
  end
  subgraph TO-BE
    B1[Orden digital en tablet] --> B2[Validación automática de datos]
    B2 --> B3{¿Completa?}
    B3 -- No --> B4[Aviso en pantalla con el dato faltante]
    B4 --> B2
    B3 -- Sí --> B5[Arranca la máquina]
  end
```

## Resumen del cambio (completar al final)

| Indicador | As-is | To-be | Cómo se mide |
|---|---|---|---|
| Pasos totales | | | |
| Tiempo de ciclo / preparación | | | |
| Puntos de doble carga | | | |
| Descartes en el arranque | | | |
| Roles que cambian su tarea | | | |

## Checklist

- [ ] El as-is se validó con quien hace el trabajo.
- [ ] Hay tiempos reales (medidos u observados), no solo estimados.
- [ ] Cada dolor tiene una evidencia.
- [ ] El to-be no corrige todo: ataca los 2-3 dolores principales.
- [ ] Se identificó qué roles cambian de tarea y cómo se los capacita.
