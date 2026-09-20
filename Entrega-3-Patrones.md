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
| **Outbox transaccional** | Publicar hechos durables en la misma transacción del estado de negocio | [`OutboxTransaccional`](Entrega-2-Arquitectura-de-referencia#componentes-e-interfaces) · [AD-002](ADR-002-Mensajeria-del-bus-de-eventos) | A-1 · consistencia | 🟡 |
| **CQRS** | Separar lecturas de la autoridad transaccional; proyecciones reconstruibles | [`arquitectura de referencia`](Entrega-2-Arquitectura-de-referencia#5-persistencia-y-modelos-de-lectura) · [AD-003](ADR-003-Consistencia-por-tipo-de-inventario) | A-10 · escalabilidad | 🟡 |
| **Back pressure / válvula de admisión** | Frenar la entrada antes de ahogar el núcleo transaccional; la fila Space-Based como regulador | [`inyección de fallos`](Entrega-2-Inyeccion-de-fallos#catálogo-de-fallos) · [AD-006](ADR-006-Escalado-por-ventana) · `packages/admission-identity/src/domain/queue.ts` | A-6 · A-9 · resiliencia | 🟡 |

## Patrones de diseño de software

| Patrón | Para qué | Dónde está la evidencia | Atributos | Estado |
|---|---|---|---|---|
| **Repository** | Ocultar la persistencia detrás de un puerto por agregado y poder probar el dominio sin base de datos | [`repositories.ts`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/ports/repositories.ts) · dobles en `packages/sales/tests/doubles/` | testeabilidad · A-12 | ✅ |
| **Idempotencia** | Un webhook repetido produce el mismo resultado: un solo cobro, una sola boleta | [`Pago.registrarConfirmacion`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/domain/payment.ts) · UT-09 en el [plan de pruebas](Entrega-2-Plan-de-pruebas) | A-1 · confiabilidad | ✅ |
| **Domain Events (Observer)** | Publicar hechos confirmados para que emisión, proyecciones y auditoría reaccionen sin acoplar al emisor | [`events.ts`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/domain/events.ts) · [`PublicadorDeEventos`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/ports/services.ts) | desacoplamiento · A-1 | ✅ |
| **Value Objects** | Hacer imposibles los valores inválidos y calcular sin efectos colaterales | [`Dinero` y `Porcentaje`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/shared-kernel/src/money.ts) · [`Aforo`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/domain/inventory.ts) · [`DesglosePrecio`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/domain/pricing.ts) | corrección · R13 | ✅ |
| **Factory Method** | Única forma de construir un agregado válido; las reglas se verifican al nacer | `Reserva.crear` en [`reservation.ts`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/domain/reservation.ts) · `Pago.iniciar` · `Discrepancia.abrir` · `Boleta.emitir` | invariantes R1–R14 | ✅ |
| **Domain Service** | Sacar del agregado la política que no le pertenece | [`CalculadoraDePrecio`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/src/domain/pricing.ts) · [diagrama de clases](Entrega-2-Diagrama-de-clases#precio-desglose-y-calculadora) | A-12 · R13 | ✅ |
| **Adapter** | Traducir el mundo externo al lenguaje del dominio | [`AdaptadorDePasarelaTokenizada` y `ValidadorJwtDeAdmision`](Entrega-2-Diagrama-de-clases#adaptadores) · `FakePaymentGateway` en [`tests/doubles/`](https://github.com/alejoriosm04/TicketRight/blob/main/packages/sales/tests/doubles/fake-payment-gateway.ts) | A-4 · A-12 | 🟡 |
| **Circuit breaker** | Evitar fallas en cascada cuando la pasarela está lenta o caída | [IF-01](Entrega-2-Inyeccion-de-fallos) · pendiente de implementar en el adaptador de pasarela | A-1 · resiliencia | 🟡 |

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
