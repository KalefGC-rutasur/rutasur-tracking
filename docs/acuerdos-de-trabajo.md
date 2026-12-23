# Acuerdos de trabajo — RutaSur Tracking (RST)

## 1. Workflow del tablero

| Estado | Qué significa | Quién mueve la tarjeta y cuándo |
|---|---|---|
| To Do | Elemento priorizado que nadie ha empezado | Entra aquí al crearse; se ordena en el backlog |
| In Progress | Hay una rama abierta con su clave | Quien toma la historia, al crear la rama |
| Done | Cumple la Definition of Done y está en `main` | El flujo de PR fusionado; a mano solo si el flujo falla |

No usamos un estado In Review: la revisión ya ocurre en el pull request.

Automatizaciones activas:

- `RST-Bug entra priorizado`: cuando se crea un bug, le asigna prioridad High.
- `RST – Tomar historia`: cuando una historia pasa a In Progress, la asigna y comenta la rama sugerida.
- `RST – PR fusionado → Done`: cuando se fusiona un PR y la historia no tiene otros abiertos, la pasa a Done.

Límite conocido: en RST-4 y RST-6 el flujo de PR fusionado se detuvo en la condición `development[pullrequests].open = 0`, que Jira evaluó uno o dos segundos después del merge. Después de cada merge se revisa el tablero y, si hace falta, se mueve la tarjeta a mano.

## 2. Definition of Done

Una historia está en Done solo cuando:

- [ ] Cada criterio de aceptación que implementa tiene al menos un test.
- [ ] El check `tests` está en verde.
- [ ] Un colaborador aprobó el PR.
- [ ] El cambio está fusionado en `main`.
- [ ] El README describe la función nueva.

Qué parte se comprueba sola: GitHub exige el PR, 1 aprobación y el check `tests` con la protección de `main`, también para el dueño del repo. Jira cierra la tarjeta con el flujo de PR fusionado. Los tests por criterio y el README dependen de quien hace el cambio y de quien lo revisa.

Si una historia no cumple la DoD, no se da por terminada: vuelve a In Progress o, si el sprint se cierra, al backlog. Pasó con RST-6: su primer PR (#4) se fusionó con un test en rojo antes de proteger `main`, y se corrigió en el PR #5.

## 3. Convenciones de nombres

- Rama: `RST-n-descripcion-corta`, por ejemplo `RST-4-registrar-evento`.
- Commit: `RST-n Verbo en presente + qué cambia`, por ejemplo `RST-4 Agrega tests del registro de eventos`.
- Título del PR: `RST-n` + título del elemento en Jira.
- La clave va siempre en MAYÚSCULAS: es lo que vincula ramas, commits, PR y builds con Jira.
- Smart commits: solo `#comment`, para dejar una nota en la historia. No se usa `#done`, porque de eso se encarga el flujo.

## 4. Backlog

- Quién lo mantiene y lo prioriza: Kalef Galindo, como Product Owner del proyecto.
- Cómo se escribe una historia: "Como <persona>, quiero <acción>, para <beneficio>", con al menos 2 escenarios Dado / Cuando / Entonces.
- Qué se estima y con qué escala: solo las historias, en story points (1, 2, 3, 5 u 8). Una historia de 8 se parte en dos. Bugs, tasks y subtareas no llevan puntos.

## 5. Lectura de las métricas del Sprint 1

- Velocity: compromiso 0 y completado 10 puntos (RST-2 = 2, RST-4 = 5, RST-6 = 3). El compromiso sale en 0 porque al iniciar el sprint las historias no estaban estimadas o no estaban dentro: se agregaron después.
- Burndown: línea plana en 0 hasta el 23-dic, y ese día picos de 2 y 3 puntos que vuelven a 0. El trabajo se concentró al final y el gráfico no sirvió para anticipar riesgos.
- Lead time y cycle time: el cycle time va de 42 minutos a 6 días y 17 horas (RST-4), con una mediana de 1 h 2 min. El lead time de las 3 historias fue de unos 16 días. Casi todo fue espera, no trabajo.
- Conclusión accionable para el Sprint 2: estimar todas las historias antes de pulsar Start sprint, comprometer como máximo 10 puntos y tener una sola historia en In Progress a la vez.
- Límite de esta lectura: es un solo sprint con 4 elementos terminados. La velocity tiene un único punto y los promedios no muestran una tendencia.
