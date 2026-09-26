# Autoevaluación — Entrega 3 (criterio 5, valor adicional +10 %)

> Reflexión del equipo al cierre de la implementación, escrita con el repositorio abierto al
> lado. Responde a lo que pide la [rúbrica](Entrega-3-Rubrica#5-autoevaluación-valor-adicional--10):
> logros, dificultades, mejoras y propuestas de evolución, sin inflar nada.

## De dónde partimos

Llegamos a esta entrega con el diseño cerrado y con una regla que nos pusimos desde el
principio: no rediseñar. El reto no era inventar una arquitectura nueva sino demostrar que la
que habíamos dibujado en la Entrega 2 funcionaba, que se podía observar y que aguantaba cuando
algo se rompía. Dicho así suena sencillo. En la práctica fue la entrega en la que más veces
descubrimos que algo que creíamos resuelto no lo estaba.

Lo que hay hoy es una aplicación de venta de boletas que recorre de punta a punta admisión,
reserva, pago y emisión contra PostgreSQL, Redis y Kafka reales, con una plataforma web en
`/app` que la muestra como lo que quiere ser: una ticketera. Detrás está la SAGA del
[diagrama de secuencia](Entrega-2-Diagrama-de-secuencia) con sus caminos de error,
las catorce reglas de negocio cubiertas por los veintiún casos del
[plan de pruebas](Entrega-2-Plan-de-pruebas), una plataforma de observabilidad
con quince alertas atadas a atributos de calidad y cuatro experimentos de fallos con su
[bitácora](Entrega-3-Bitacora-de-fallos). Las doce raíces del
[modelo de dominio](Entrega-2-Modelo-de-dominio) tienen código.

## Lo que salió bien, y por qué nos importa

Si tuviéramos que elegir un solo logro, no sería una funcionalidad sino un momento: cuando la
inyección de fallos encontró algo de verdad. En IF-03 congelamos PostgreSQL esperando ver un
rechazo ordenado y lo que vimos fue un servicio colgado, sin timeout de cliente, y un relay de
outbox capaz de tumbar el proceso con un rechazo no manejado. Lo corregimos con timeouts
acotados, un relay tolerante y una red de seguridad para `unhandledRejection`, y repetimos el
experimento hasta que pasó. Hasta ese día el caos era, para nosotros, un requisito de la
rúbrica; desde ese día lo entendimos como una herramienta.

El segundo momento fue más incómodo. Preparando las pruebas de carga mandamos cinco webhooks
del mismo pago al mismo tiempo y el sistema emitió siete boletas. La aplicación no abría
transacciones: el `FOR UPDATE` de la localidad se soltaba al terminar la sentencia. Nada lo
había detectado, ni las pruebas unitarias (que corren en memoria), ni IF-01 (que reenvía
webhooks en serie), ni la métrica de sobreventa, que valía cero pasara lo que pasara. Lo
arreglamos con una unidad de trabajo por cada `[COMMIT]` del diagrama de secuencia, cinco
pruebas de integración contra PostgreSQL en el CI y una métrica de sobreventa que ahora se
calcula desde las tablas. El detalle está en el
[§7 de la auditoría de coherencia](Entrega-3-Coherencia#7-hallazgo-posterior-sobreventa-por-falta-de-transacciones).
Nos da un poco de vergüenza que existiera, pero es probablemente la evidencia más honesta que
tenemos de que probar sirvió para algo más que adornar el informe.

También estamos contentos con que el dominio se parezca al modelo. Las reglas viven como
métodos de los agregados y no regadas por los controladores, y la frontera de `Boleta`
([AD-008](ADR-008-Boleta-en-derecho-de-asistencia)) se respeta: `sales` nunca
importa `entitlements`, la emisión cruza por el puerto `EmisorDeBoletas`. Y cada patrón y cada
homólogo local de AWS está trazado hasta su ADR y su atributo en [`patrones.md`](Entrega-3-Patrones)
y [`fidelidad-arquitectonica.md`](Entrega-3-Fidelidad-arquitectonica), que es justo lo que vamos a
necesitar en la defensa.

## Lo que nos costó

La primera pared fue física: nuestras máquinas no aguantaban el stack. Con Kafka y la
observabilidad arriba, Docker sobre WSL se caía. Terminamos moviendo el trabajo a GitHub
Codespaces con un devcontainer, y funcionó, pero tuvo un precio: parte de la campaña de
fallos corrió sin Grafana y con la fila en memoria, así que esas corridas no tienen la
evidencia visual que nos habría gustado.

La segunda fue más sutil. Cuando añadimos el rate-limiting del borde de seguridad, IF-05
empezó a dar 0 de 8 incluso en la línea base, porque un solo fan haciendo todas las peticiones
parecía un bot. Nadie lo notó hasta que repetimos la campaña. Lo resolvimos usando ocho fans
distintos, pero la lección se quedó: un cambio transversal puede invalidar en silencio pruebas
que nadie volvió a correr.

Luego estuvo la tensión entre fidelidad y alcance. Reproducir AWS con Multi-AZ, API Gateway,
Cognito, KMS y EKS no cabía en el tiempo ni en las máquinas que teníamos. Preferimos montar
homólogos locales equivalentes (JWT firmado, AES-256-GCM, Kafka, Redis, manifiestos de
minikube con KEDA) y decir claramente qué es cada uno, antes que simular a medias algo que no
podíamos sostener.

Y la documentación se nos quedó atrás. En algún momento `ESTADO.md` seguía diciendo que el
código no había empezado cuando ya íbamos en el quinto incremento. Tuvimos que parar, hacer
una [auditoría de coherencia](Entrega-3-Coherencia) y volver a alinear lo escrito con
lo hecho. Aún hoy es algo que tenemos que vigilar a mano.

## Lo que decidimos dejar por fuera

Hay cosas que no están y que sabemos que no están. El contexto de Oferta de eventos tiene sus
agregados (`Evento`, `Recinto`, `Promotor` con su convenio, reglas de venta y reventa,
cancelación y la regla R1 del recinto) para que ninguna raíz del modelo quedara sin código,
pero la gestión del catálogo por parte del promotor no está en la demo: el catálogo se
consume como lectura CQRS. `Localidad`, `Aforo` y `Silla` viven en venta y no en catálogo,
por [AD-003](ADR-003-Consistencia-por-tipo-de-inventario), y eso está justificado en la
auditoría. Nos concentramos en el camino de venta porque es donde está el valor.

Tampoco hay un circuit breaker completo. Hay reintentos acotados, timeouts y compensación,
pero no el disyuntor con estados abierto y semiabierto. Para la demo alcanza; para producción
sería deuda. La infraestructura de producción (Multi-AZ, RDS Proxy, sharding de Redis,
OpenSearch, Argo CD, Terraform, KEDA escalando en un clúster real) sigue siendo diseño y no
despliegue. IF-04, la pérdida de la proyección de Redis, quedó como quinto experimento de
respaldo, porque la rúbrica pide cuatro de tipos distintos y esos cuatro están hechos. Y la
prueba de concurrencia sobre el aforo necesita PostgreSQL: sin base se salta, en el CI y en
Codespaces sí corre.

## Lo que aprendimos

Aprendimos que la arquitectura hexagonal no es solo una forma bonita de ordenar carpetas.
Poder reiniciar el coordinador en IF-02 sin perder estado, o rechazar de forma acotada con la
base caída en IF-03, fue posible porque el estado de negocio vive en PostgreSQL y el dominio
no sabe nada de infraestructura. Ahí se pagó lo que nos había costado respetarla.

Aprendimos, sobre todo, que en una venta de alta demanda la idempotencia y las transacciones
no son detalles. Nuestras dos fallas más serias, el webhook repetido y la sobreventa, fueron
de concurrencia. El diseño ya las anticipaba; lo que no hicimos al principio fue probarlas
como se van a presentar en la vida real, todas a la vez.

Aprendimos que una métrica tiene que poder moverse antes de que uno confíe en ella. Una
sobreventa que siempre marca cero es peor que no medir nada, porque tranquiliza. Ahora, antes
de creerle a una alerta, verificamos que la métrica reacciona.

Y aprendimos que mantener la documentación al día es parte del trabajo y no algo que se hace
al final si sobra tiempo. Cuando `ESTADO.md` no dice la verdad, el siguiente que llega, sea
una persona o un agente, trabaja sobre una idea equivocada del proyecto.

## Hacia dónde lo llevaríamos

Si el proyecto siguiera, lo primero sería cerrar el circuit breaker alrededor de la pasarela,
con su umbral de apertura, su estado semiabierto y su estado expuesto como métrica. Después
completaríamos Oferta de eventos para que un promotor pueda crear su evento con su convenio y
el catálogo deje de ser solo lectura. Ejecutaríamos IF-04 y capturaríamos Grafana durante los
cinco fallos.

En carga ya tenemos una primera campaña: los cuatro escenarios de la
[volumetría](Entrega-2-Volumetria) corrieron en local a escala 0,05, con los
umbrales cumplidos y sin sobreventa ([`pruebas-de-carga.md`](Entrega-3-Pruebas-de-carga)). Lo que
falta es repetirla en Codespaces con Redis y Kafka, a más escala, con una resistencia de
verdad (la local duró tres minutos) y buscando el multiplicador en el que el sistema se
quiebra, que todavía no encontramos. Queremos también desplegar en minikube o k3d con KEDA
para mostrar el autoescalado por lag funcionando y no solo declarado. Y, por último, la deuda
que el propio [AD-004](ADR-004-Datos-personales) reconoce:
rotación de llaves y pruebas de seguridad automatizadas.

## Nuestra nota, con franqueza

Creemos que lo que funciona funciona de verdad y está probado, y que lo que falta está dicho
en voz alta y no escondido. El recorrido crítico y sus reglas están sólidos; nuestro mayor
riesgo no es el código sino las evidencias visuales, el video y las capturas de Grafana
durante los fallos y la carga, que dependen de levantar el stack completo en Codespaces. Si
tuviéramos una semana más, no la gastaríamos reescribiendo el dominio: la gastaríamos en el
clúster y en llevar la carga hasta encontrar dónde se rompe.
