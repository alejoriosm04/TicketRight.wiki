# Autoevaluación — Entrega 3 (criterio 5, valor adicional +10 %)

> Reflexión del equipo sobre el proyecto integrador completo, del caso de negocio a la
> implementación. Responde a lo que pide la [rúbrica](Entrega-3-Rubrica#5-autoevaluación-valor-adicional--10):
> logros, dificultades, mejoras y propuestas de evolución.

## La idea

El 7 de septiembre elegimos una boletería para eventos de alta demanda
([AD-001](ADR-001-Idea-de-negocio)) porque tenía un problema de arquitectura
imposible de esquivar: que el dinero cobrado y el derecho a entrar coincidan cuando miles
compran a la vez sobre un aforo fijo. Fue una buena elección: cada decisión posterior se
pudo justificar volviendo a esa frase.

## Caso de negocio

Lo mejor que nos dejó fue una disciplina: marcar cada cifra como verificada o supuesta y
preferir un `PENDIENTE` a un número inventado. También nos dejó los
[doce atributos de calidad](Entrega-1-Atributos-de-calidad) con umbral, que
terminaron sosteniendo los ADR, las pruebas de carga y las alertas.

Nos equivocamos al cambiar el nombre a TicketRight a última hora: el `.docx` entregado quedó
citando el Canvas con el nombre viejo, y el cambio nunca se registró como decisión. Y los
doce umbrales, aunque los usamos todo el proyecto, nunca los ratificamos formalmente como
equipo.

## Modelamiento

Los cinco ADR que aceptamos el 16 de septiembre no se movieron durante la implementación;
eso habla bien de cómo se tomaron. Revisar el modelo de dominio y el diagrama de clases
varias veces pareció excesivo en su momento, pero permitió que el código se pareciera al
modelo sin reinterpretarlo.

Lo difícil fue diseñar pruebas, volumetría, observabilidad y fallos sin poder ejecutar nada.
El diseño anticipó los riesgos correctos, pero anticipar no es verificar. Además gastamos
demasiado tiempo en la composición de los diagramas y cerramos con cabos sueltos: el
prototipo desplegado desactualizado y la plantilla de ADR en Excel con otra numeración.

## Implementación

Hoy la venta funciona de punta a punta (admisión, reserva, pago y emisión) contra
PostgreSQL, Redis y Kafka reales, con una plataforma web en `/app`, los veintiún casos del
plan de pruebas en verde, quince alertas ligadas a atributos y cuatro experimentos de fallos
en la [bitácora](Entrega-3-Bitacora-de-fallos). Las doce raíces del modelo tienen código.

Dos momentos definieron la entrega. En IF-03 congelamos PostgreSQL y el servicio se colgó en
vez de rechazar ordenadamente; lo corregimos y repetimos el experimento. Ahí dejamos de ver
el caos como un requisito y empezamos a verlo como una herramienta. El segundo fue más
incómodo: cinco webhooks simultáneos del mismo pago emitieron siete boletas, porque la
aplicación no abría transacciones y la métrica de sobreventa valía cero pasara lo que pasara.
Nos da algo de vergüenza que fallara justo el problema que elegimos resolver, pero lo
encontramos nosotros, lo corregimos y hoy lo cubren pruebas de integración en el CI
([§7 de la auditoría](Entrega-3-Coherencia#7-hallazgo-posterior-sobreventa-por-falta-de-transacciones)).

También nos costó que nuestras máquinas no aguantaran el stack, lo que nos llevó a
Codespaces, y que el rate-limiting invalidara en silencio IF-05 hasta que repetimos la
campaña. Donde reproducir AWS no era viable usamos homólogos locales y lo dijimos
explícitamente en [`fidelidad-arquitectonica.md`](Entrega-3-Fidelidad-arquitectonica).

## Lo que dejamos por fuera, a conciencia

- La gestión del catálogo por el promotor: Oferta de eventos tiene su dominio, pero en la
  demo solo se lee.
- El circuit breaker completo: hay reintentos, timeouts y compensación, no el disyuntor.
- La infraestructura de producción (Multi-AZ, Terraform, KEDA en clúster real): es diseño,
  no despliegue.
- IF-04, que quedó de respaldo porque los cuatro experimentos pedidos ya están.

## Cómo trabajamos

Tomar el Markdown como fuente de verdad y generar desde ahí el Word, el Excel y la wiki nos
ahorró mucho trabajo. Lo que no previmos es que, con tres personas y varios agentes de IA en
el mismo repositorio, mantener el estado escrito fiel a la realidad sería un trabajo en sí
mismo. Se nos desalineó dos veces (el Word de la Entrega 1 y `ESTADO.md` en la Entrega 3), y
las dos veces lo corregimos a mano.

## Lo que aprendimos

- El caso de negocio no es un documento aparte: los atributos de la primera semana
  justificaron las decisiones de la segunda y midieron el código de la tercera.
- La arquitectura hexagonal se pagó bajo fallo: pudimos reiniciar o perder la base sin
  perder estado porque el dominio no sabe nada de infraestructura.
- Un diseño que anticipa un riesgo no lo resuelve; hay que probarlo como ocurre en la
  realidad, todo a la vez.
- Una métrica que nunca se mueve es peor que no medir, porque tranquiliza.

## Qué haríamos después

1. Ratificar los doce umbrales y validar los supuestos pendientes del caso de negocio.
2. Cerrar el circuit breaker de la pasarela y exponer su estado como métrica.
3. Completar Oferta de eventos para que el promotor cree sus eventos.
4. Llevar la [carga](Entrega-3-Pruebas-de-carga), que ya pasó en local a escala 0,05 sin
   sobreventa, a Codespaces con más escala y resistencia larga, hasta encontrar dónde se
   rompe.
5. Desplegar en minikube o k3d para mostrar KEDA escalando de verdad.
6. Rotación de llaves y pruebas de seguridad automatizadas, la deuda que reconoce
   [AD-004](ADR-004-Datos-personales).

## Nuestra nota, con franqueza

El proyecto es coherente de punta a punta: la idea, los atributos, los ADR y el código
hablan del mismo problema. Lo que funciona está probado y lo que falta está dicho. Nuestras
debilidades están en los bordes: umbrales sin ratificar, entregables que se desalinearon y,
hoy, las evidencias visuales de la demo. Con una semana más no reescribiríamos el dominio;
la usaríamos para llevar el sistema al clúster y a la carga hasta que se rompa.
