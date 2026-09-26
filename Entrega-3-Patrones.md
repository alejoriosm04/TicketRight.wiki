# Patrones utilizados en TicketRight

> Criterio 4 de la [rúbrica del Entregable 3](Entrega-3-Rubrica): identificar los patrones,
> justificarlos, relacionarlos con los atributos de calidad y mostrar la evidencia en el
> código y en la documentación. Insumo de clase:
> [patrones de diseño](Curso-Clase-05-06-Evolutivas-patrones-DDD#diapositiva-48--proyecto-integrador-patrones-de-diseño),
> [idempotencia](Curso-Clase-05-06-Evolutivas-patrones-DDD#diapositiva-50--qué-es-la-idempotencia),
> [back pressure](Curso-Clase-05-06-Evolutivas-patrones-DDD#diapositiva-51--funcionamiento-del-patrón-back-pressure)
> y [circuit breaker](Curso-Clase-05-06-Evolutivas-patrones-DDD#diapositiva-52--funcionamiento-del-patrón-circuit-breaker).

Estados: ✅ implementado y probado · 🟡 diseñado, pendiente en los adaptadores · ⚪ no aplica.

## Patrones de arquitectura

| Patrón | Para qué | Dónde está la evidencia | Atributos | Estado |
|---|---|---|---|---|
| **Ports & Adapters (hexagonal)** | Aislar dominio y aplicación de la infraestructura; el dominio no conoce HTTP, PostgreSQL ni Kafka | [`diagrama de clases`](Entrega-2-Diagrama-de-clases#capas-y-patrones) · `packages/sales/src/{domain,application,ports}` · [AD-007](ADR-007-Stack-de-implementacion) | A-12 · mantenibilidad · testeabilidad | ✅ |
| **Bounded Contexts + Anti-Corruption Layer** | Separar los cuatro contextos del modelo; la emisión cruza por un contrato en vez de compartir el agregado | [`modelo de dominio`](Entrega-2-Modelo-de-dominio#contextos-acotados) · `packages/*` · `packages/shared-kernel/src/ticket-issuance.ts` · [AD-008](ADR-008-Boleta-en-derecho-de-asistencia) | A-12 · evolución independiente | ✅ |
| **SAGA orquestada** | Coordinar reserva → pago → emisión → compensación cuando la pasarela es externa y ambigua | [`OrquestadorDeCompra`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/application/purchase.ts) · [AD-002](ADR-002-Mensajeria-del-bus-de-eventos) · [diagrama de secuencia](Entrega-2-Diagrama-de-secuencia) | A-1 · resiliencia | ✅ |
| **Outbox transaccional** | Publicar hechos durables en la misma transacción del estado de negocio | [`PublicadorDeEventosOutbox`](https://github.com/alejoriosm04/TicketRight/blob/main/apps/ventas/src/adapters/outbox.ts) · [`RelayDeOutboxKafka`](https://github.com/alejoriosm04/TicketRight/blob/main/apps/ventas/src/adapters/kafka.ts) · [AD-002](ADR-002-Mensajeria-del-bus-de-eventos) | A-1 · consistencia | ✅ |
| **CQRS** | Separar lecturas de la autoridad transaccional; proyecciones reconstruibles | PostgreSQL (comando) + Redis (fila) + proyección de eventos (`eventos_consumidos`) · [AD-003](ADR-003-Consistencia-por-tipo-de-inventario) | A-10 · escalabilidad | ✅ |
| **Back pressure / válvula de admisión** | Frenar la entrada antes de ahogar el núcleo transaccional; la fila Space-Based como regulador | [`SalaDeEsperaRedis`](https://github.com/alejoriosm04/TicketRight/blob/main/apps/ventas/src/adapters/waiting-room-redis.ts) · [`GestorDePerfiles`](https://github.com/alejoriosm04/TicketRight/blob/main/apps/ventas/src/adapters/operational-profiles.ts) · [AD-006](ADR-006-Escalado-por-ventana) | A-6 · A-9 · resiliencia | ✅ |
| **Space-Based (fila en memoria distribuida)** | Absorber la multitud fuera de PostgreSQL; la proyección de fila en Redis, reconstruible desde el registro durable | [`SalaDeEsperaRedis`](https://github.com/alejoriosm04/TicketRight/blob/main/apps/ventas/src/adapters/waiting-room-redis.ts) (llaves `fila:{evento}:{turno}`) · [AD-006](ADR-006-Escalado-por-ventana) | A-4 · A-9 · escalabilidad | ✅ |
| **Autoescalado por lag (KEDA)** | Escalar consumidores según el trabajo pendiente del bus, no por CPU | [`ScaledObject`](https://github.com/alejoriosm04/TicketRight/blob/main/deploy/k8s/40-keda-scaledobject.yaml) con el escalador de Kafka sobre el lag del grupo `ventas-proyecciones` (el mismo que el tablero muestra como `ticketright_consumer_lag`) · [AD-006](ADR-006-Escalado-por-ventana) | A-6 · escalabilidad | ✅ |

## Patrones de diseño de software

| Patrón | Para qué | Dónde está la evidencia | Atributos | Estado |
|---|---|---|---|---|
| **Unidad de trabajo** | Que cada paso de la SAGA confirme junto o no confirme: el bloqueo de la localidad dura hasta el `COMMIT` y el evento del outbox sale con su estado | Puerto [`UnidadDeTrabajo`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/ports/services.ts) · adaptador [`BaseTransaccional`](https://github.com/alejoriosm04/TicketRight/blob/main/apps/ventas/src/db/connection.ts) · [`concurrencia-aforo.test.ts`](https://github.com/alejoriosm04/TicketRight/blob/main/apps/ventas/tests/concurrencia-aforo.test.ts) · [AD-003](ADR-003-Consistencia-por-tipo-de-inventario) | A-2 · A-1 · consistencia | ✅ (22 sep) |
| **Repository** | Ocultar la persistencia detrás de un puerto por agregado y poder probar el dominio sin base de datos | [`repositories.ts`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/ports/repositories.ts) · dobles en `packages/sales/tests/doubles/` | testeabilidad · A-12 | ✅ |
| **Idempotencia** | Un webhook repetido produce el mismo resultado: un solo cobro, una sola boleta | [`Pago.registrarConfirmacion`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/domain/payment.ts) · UT-09 en el [plan de pruebas](Entrega-2-Plan-de-pruebas) | A-1 · confiabilidad | ✅ |
| **Domain Events (Observer)** | Publicar hechos confirmados para que emisión, proyecciones y auditoría reaccionen sin acoplar al emisor | [`events.ts`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/domain/events.ts) · [`PublicadorDeEventos`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/ports/services.ts) | desacoplamiento · A-1 | ✅ |
| **Value Objects** | Hacer imposibles los valores inválidos y calcular sin efectos colaterales | [`Dinero` y `Porcentaje`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/shared-kernel/src/money.ts) · [`Aforo`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/domain/inventory.ts) · [`DesglosePrecio`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/domain/pricing.ts) | corrección · R13 | ✅ |
| **Factory Method** | Única forma de construir un agregado válido; las reglas se verifican al nacer | `Reserva.crear` en [`reservation.ts`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/domain/reservation.ts) · `Pago.iniciar` · `Discrepancia.abrir` · `Boleta.emitir` | invariantes R1–R14 | ✅ |
| **Domain Service** | Sacar del agregado la política que no le pertenece | [`CalculadoraDePrecio`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/domain/pricing.ts) · [diagrama de clases](Entrega-2-Diagrama-de-clases#precio-desglose-y-calculadora) | A-12 · R13 | ✅ |
| **Adapter** | Traducir el mundo externo al lenguaje del dominio | [`PasarelaSimulada`](https://github.com/alejoriosm04/TicketRight/blob/main/apps/ventas/src/adapters/simulated-gateway.ts) · [`ValidadorJwtDeAdmision`](https://github.com/alejoriosm04/TicketRight/blob/main/apps/ventas/src/adapters/jwt-admission.ts) · [`EmisorDeBoletasPostgres`](https://github.com/alejoriosm04/TicketRight/blob/main/apps/ventas/src/adapters/postgres/ticket-issuer.ts) | A-4 · A-12 | ✅ |
| **Timeouts acotados** | Que una dependencia caída (PostgreSQL, pasarela) falle rápido y controlado, no cuelgue el servicio | [`crearPool`](https://github.com/alejoriosm04/TicketRight/blob/main/apps/ventas/src/db/connection.ts) (`query_timeout`) · verificado en [IF-03](Entrega-3-Bitacora-de-fallos) | A-1 · A-6 · resiliencia | ✅ |
| **JWT firmado / token de admisión** | Autorizar el checkout con un permiso corto, firmado y de un solo uso lógico | [`admission-token.ts`](https://github.com/alejoriosm04/TicketRight/blob/main/apps/ventas/src/security/admission-token.ts) · [AD-004](ADR-004-Datos-personales) | A-11 · seguridad | ✅ |
| **Rate limiting (token bucket) + detección de bots** | Frenar el abuso en el borde antes de que consuma el núcleo | [`edge-gateway.ts`](https://github.com/alejoriosm04/TicketRight/blob/main/apps/ventas/src/security/edge-gateway.ts) · [AD-004](ADR-004-Datos-personales) | A-9 · A-11 · seguridad | ✅ |
| **Cifrado de datos personales** | Hacer ilegible la PII en reposo; el resto del sistema usa ids opacos | [`crypto-utils.ts`](https://github.com/alejoriosm04/TicketRight/blob/main/apps/ventas/src/security/crypto-utils.ts) (AES-256-GCM, homólogo KMS) · [AD-004](ADR-004-Datos-personales) | A-11 · privacidad | ✅ |
| **Circuit breaker** | Evitar fallas en cascada cuando la pasarela está lenta o caída | Reintentos acotados y compensación en el [`OrquestadorDeCompra`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/application/purchase.ts); el disyuntor completo con umbral de apertura queda como deuda | A-1 · resiliencia | 🟡 |

## Patrones que no aplicamos, y por qué

| Patrón de la clase 5-6 | Por qué no está | Cuándo aplicaría |
|---|---|---|
| **Strangler fig** | TicketRight es un sistema nuevo: no hay monolito que estrangular | Si se migrara un sistema de boletería existente |
| **Branch by abstraction** | Se usa para cambiar una implementación con el sistema en producción; aquí no hay legado | Si se reemplazara la pasarela o el motor de inventario en caliente |
| **Parallel run (ejecución en sombra)** | Requiere dos implementaciones completas para comparar resultados | Para validar un cambio de motor de precios o de inventario |

*Fitness functions:* la [cláusula de coherencia](Curso-Clase-05-06-Evolutivas-patrones-DDD#diapositiva-12--fitness-functions-definición)
se materializa en el CI (`npm run typecheck` + `npm test` en cada push) y en las alertas de
observabilidad; es la forma concreta de proteger A-12 entre entregas.

## Cómo defender este catálogo

Para cada patrón de las tablas: qué problema resolvía, qué alternativa simple se descartó y
qué atributo de calidad lo justifica. La fuente son los ADR de
[`../decisiones/`](ADR); el detalle de cada patrón de la clase está en las
diapositivas 47 a 52 de [`clase-05-06.md`](Curso-Clase-05-06-Evolutivas-patrones-DDD).
