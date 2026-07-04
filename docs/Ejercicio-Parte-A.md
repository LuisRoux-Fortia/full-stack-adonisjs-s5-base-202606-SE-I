 # Revisión de tu backlog de historias de usuario #

¿Siguen teniendo sentido las historias tal como las generaste? ¿El alcance sigue ceñido al MVP del PRD, o se coló alguna que la IA "inventó" fuera de scope?
Sí, las User Stories que generé en la S4 siguen ceñidas al MVP. No se coló ninguna feature fuera de scope.

¿Hay historias cuyos criterios de aceptación ahora ves incompletos o poco verificables?
Sí — hay varios que fallan por incompletos y otros por poco verificables:
- Hay una historia que generé en la S3 que habla de login y de logout, pero deberían ser dos historias de usuario diferentes.
- Hay una historia que generé en la S4 que habla de desconectarse de Google pero no hay una historia que contemple si el usuario se vuelve a conectar.
- Hay otra historia que generé en la S4 que explica que el usuario puede filtar las tareas por estado, pero los críterios de aceptación solo hablan de dos estados (pending/completed) y existen 3 estados (pending/completed/archived).
- Los riesgos enumerados en el PRD, no hay sido definidos, así que crean criterios de aceptación vagos en varias historias.

¿Hay historias que han cambiado de naturaleza desde entonces?
Si, hay varias historias que deben ser cambiado de naturaleza porque hay que descomponerlas en varias historias.

¿Hay historias nuevas que no aparecieron cuando lo generaste y que ahora sí deberían estar?
Si, es necesario crear nuevas historias

Al contrastar con el backlog que el mentor construyó en el directo de S4 sobre Linear: ¿qué priorizaste distinto tú? ¿Quién acertó y por qué?
Como no recibimos el respositorio del mentor para poder comparar, la única diferencia evidente es que el mentor subió el backlog a Linear.

# Ajustes #

Ajuste 1: Dividir la historia de login/logout en dos historias independientes (una para "iniciar sesión" y otra para "cerrar sesión"), y descomponer las demás historias que agrupan más de un comportamiento.
Motivo: En la revisión identifiqué que esa historia mezcla dos flujos distintos. Desde la S4 has aprendido que una historia con dos verbos de usuario genera criterios de aceptación mezclados y menos verificables; separarlas da unidades más pequeñas, testeables y priorizables por separado.

Ajuste 2: Alinear la historia de "filtrar tareas por estado" con los 3 estados reales del PRD (pending / completed / archived) y crear las historias faltantes (p. ej. la de "reconectar Google" que hoy no existe frente a la de "desconectar").
Motivo: Identifiqué que los criterios de esa historia solo contemplan 2 de los 3 estados y que falta cubrir el camino de reconexión de Google. Al contrastar backlog contra el PRD desde la S4 veo que el alcance quedó incompleto respecto al modelo de datos y a los flujos reversibles; cerrar esos huecos evita features a medias y criterios que no cubren todo el comportamiento esperado.

Ajuste 3: Concretar los riesgos del PRD (sincronización con Google Calendar, OAuth, zonas horarias) antes de refinar las historias que dependen de ellos, y reescribir sus criterios de aceptación como condiciones verificables.
Motivo: Identifiqué que los riesgos del PRD no han sido definidos, así que crean criterios de aceptación vagos en varias historias. He aprendido que dejar riesgos abiertos propaga ambigüedad al backlog: sin definirlos (idealmente con un spike técnico, como sugiere el propio PRD), esas historias no son estimables ni comprobables y arrastran la vaguedad hasta la implementación.

 