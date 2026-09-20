# Estado del repositorio — TicketRight

> Archivo vivo. Quien avance algo, lo actualiza.
> Última actualización: **2026-09-19**. Este archivo registra el estado del **repositorio de
> código** y de la **Entrega 3**. La bitácora del proyecto y del curso hasta la Entrega 2
> está en [`docs/ESTADO.md`](Estado-del-curso).

## Dónde vamos

**Semana 3 de 4.** La Entrega 1 (caso de negocio) se entregó el 12 de septiembre y la
Entrega 2 (modelamiento) cerró con sus once entregables de diseño. **Entrega activa:
Entrega 3 — Implementación · Sustentación · Simulación · Defensa**, el **sábado 26 de
septiembre de 2026** (30%).

El diseño ya está hecho: **no hay que rediseñar, hay que implementar lo diseñado y
demostrarlo**. Los diseños que esta entrega convierte en realidad están en
[`docs/proyecto/02-modelamiento/`](Entrega-2).

## La Entrega 3

La rúbrica completa llegó con las clases 5 y 6
([`rubrica.md`](Entrega-3-Rubrica)); el plan de trabajo está en el
[README de la entrega](Entrega-3):

| # | Criterio | Peso | Estado |
|---|---|---|---|
| 1 | Aplicación funcionando | **40%** | 🟡 Dominio y SAGA en verde; faltan adaptadores reales y despliegue |
| 2 | Observabilidad | **20%** | 🟡 Diseño completo; falta instrumentar 3 métricas de negocio + 3 técnicas |
| 3 | Simulación y análisis de fallos | **30%** | 🟡 4 escenarios elegidos del catálogo; falta ejecutarlos y bitacorar |
| 4 | Patrones utilizados | **10%** | ✅ Catálogo en [`patrones.md`](Entrega-3-Patrones) |
| 5 | Autoevaluación | **+10%** | ⚪ Por escribir al cierre |
| 6 | Coherencia | **-10%** | 🟢 21 casos ejecutados y diagramas reconciliados; mantener al día |

La **defensa** se apoya en los ADR: para cada decisión visible en la demo hay que responder
qué atributo de calidad la justifica y qué se sacrificó a cambio
([`docs/proyecto/decisiones/`](ADR)).

**Ambiente de la demo:** local con **k3d o minikube** (el mínimo es el ambiente local; AWS es
opcional si alcanza el tiempo). Para las corridas se propone **k6 con `ramping-vus`** y, para
dar accesos sin despliegue público, **Tailscale** ([plan por criterios](Entrega-3)).

## Lo que hay que sacar

De los entregables de diseño a la ejecución. **El orden importa**: primero el esqueleto y el
caso de uso principal, y encima de eso pruebas, carga, observabilidad y fallos.

| # | Criterio | Insumo ya escrito | Qué falta |
|---|---|---|---|
| 1 | Aplicación funcionando (40%) | [AD-007](ADR-007-Stack-de-implementacion): TypeScript/Node · [arquitectura hexagonal](Entrega-2-Diagrama-de-clases) · [caso de uso](Entrega-2-Diagrama-de-secuencia) | 🟡 API Fastify + PostgreSQL + outbox + pasarela simulada en `apps/ventas`; compra completa, webhook repetido y rechazo verificados en local. `PENDIENTE: clúster k3d/minikube, más rutas y video demo` |
| 2 | Pruebas y coherencia | [Plan de pruebas](Entrega-2-Plan-de-pruebas): 21 casos UT sobre las reglas R1–R14 | ✅ Los 21 casos están escritos y en verde (38 pruebas; cobertura 78,25% sentencias). `PENDIENTE: reporte por commit y corrida en CI` |
| 3 | Observabilidad (20%) | [Observabilidad](Entrega-2-Observabilidad): las 6 métricas de la entrega, tableros y alertas | Instrumentar y demostrar con datos reales |
| 4 | Simulación de fallos (30%) | [Inyección de fallos](Entrega-2-Inyeccion-de-fallos): IF-01, IF-02, IF-03 e IF-05 elegidos | Ejecutar los 4 escenarios y escribir la bitácora |
| 5 | Carga | [Volumetría](Entrega-2-Volumetria): nominal, pico, estrés y resistencia; 30.000 usuarios en 60 s contra 5.000 boletas | Corridas y resultados |
| 6 | Patrones (10%) | [Patrones utilizados](Entrega-3-Patrones) | Revisar contra la demo y añadir capturas |
| 7 | Prototipo | [Prototipo](https://github.com/alejoriosm04/TicketRight/blob/main/docs/proyecto/02-modelamiento/prototipo/index.html): 16 pantallas, tres roles | `PENDIENTE: redesplegar en Netlify con los cambios del 18 sep` |
| 8 | Defensa y autoevaluación | [Los ADR](ADR) · [tipos de deuda técnica](Curso-Clase-05-06-Evolutivas-patrones-DDD) | Repasar trazabilidad atributo → decisión → sacrificio; escribir la autoevaluación |

## Pendientes y preguntas abiertas

- `PENDIENTE: la diapositiva 46 trae una nota manuscrita «¿Máximo?»; preguntar al profesor si la nota del entregable tiene tope.`
- `PENDIENTE: formato y duración del video demo; el ambiente será local con k3d o minikube, así que también hay que confirmar si la demo en video y los accesos por Tailscale son suficientes.`
- `PENDIENTE: ratificar los doce umbrales de` [`atributos-de-calidad.md`](Entrega-1-Atributos-de-calidad).
- `PENDIENTE: la nota y la retroalimentación de la Entrega 1.`
- `PENDIENTE: la nota de la Entrega 2, entregada por Teams el 19 de septiembre.`
- `PENDIENTE: verificar disponibilidad de dominio y marca de «TicketRight».`

## Organización del repositorio

El **19 de septiembre de 2026** la documentación del repositorio `aas` se importó a
[`docs/`](Curso) y se publicó como
[wiki](https://github.com/alejoriosm04/TicketRight/wiki). Al importar se recuperó la carpeta
`proyecto/01-caso-de-negocio/ideas/` —las cuatro ideas originales—, que estaba borrada por
accidente y dejaba 25 enlaces rotos; los tres avisos de importación están en
[`docs/README.md`](Curso), [`docs/ESTADO.md`](Estado-del-curso) y
[`docs/AGENTS.md`](https://github.com/alejoriosm04/TicketRight/blob/main/docs/AGENTS.md).

La **decisión de stack** quedó registrada como
[AD-007](ADR-007-Stack-de-implementacion) —TypeScript sobre
Node.js con Vitest, **aceptada el 20 de septiembre de 2026**— y el esqueleto está en
`packages/`: cuatro contextos hexagonales con nombre en inglés —`event-catalog`,
`admission-identity`, `sales` y `entitlements`— más `shared-kernel`, ambiente local en
`docker-compose.yml` y CI en `.github/workflows/`. Sigue el código de los veintiún casos.

La **frontera entre contextos** quedó registrada como
[AD-008](ADR-008-Boleta-en-derecho-de-asistencia): `Boleta` vive en
`@ticketright/entitlements` y la emisión viaja por el puerto `EmisorDeBoletas`; `Localidad`,
`Reserva`, `Pago` y `Discrepancia` viven en `@ticketright/sales`. Los veintiún casos del plan
de pruebas están implementados con los cuatro dobles y en verde. Las vistas del diagrama de
clases y del diagrama de secuencia se regeneraron con el puerto `EmisorDeBoletas` y la
anotación de contextos, sin cambiar los 39/37/38 presentados; Archify quedó vendorizada en
`tools/archify/`. `PENDIENTE: anexar el reporte de cobertura al paquete de la Entrega 3.`

El **20 de septiembre** se importó el material de las clases 5 y 6
([`docs/curso/clase-05-06.md`](Curso-Clase-05-06-Evolutivas-patrones-DDD), fuente
[`material/2026-09-18-19-clase-05-06.pdf`](https://github.com/alejoriosm04/TicketRight/blob/main/docs/curso/material/2026-09-18-19-clase-05-06.pdf)) y la
rúbrica del Entregable 3 quedó en
[`docs/proyecto/03-implementacion/rubrica.md`](Entrega-3-Rubrica),
con el plan por criterios en el README de la entrega y el catálogo de patrones en
[`patrones.md`](Entrega-3-Patrones).

**Incremento 1 de la aplicación (20 de septiembre):** `apps/ventas` compone Fastify +
PostgreSQL con los repositorios, el outbox transaccional y la pasarela simulada; el guion
`npm run e2e -w @ticketright/ventas` ejecuta la compra completa contra la base real, y los
perfiles `repetida` (idempotencia) y `rechaza` (compensación) quedaron verificados. El puerto
local de PostgreSQL es **5433** para no chocar con otros proyectos del equipo.

## Tablero

| # | Entrega | Peso | Fecha | Estado |
|---|---|---|---|---|
| 1 | Caso de negocio | 20% | sáb 12 sep 2026 | ✅ Entregada. Falta la nota |
| 2 | Modelamiento de la solución | 30% | sáb 19 sep 2026, 3 p.m. | ✅ **Entregada** por Teams. Falta la nota |
| 3 | Implementación, sustentación y defensa | 30% | **sáb 26 sep 2026** | ⚪ **Activa.** Sin empezar el código |
