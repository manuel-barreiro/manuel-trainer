# PROFILE — Manuel

Datos estables del atleta. Cambian poco. Las reglas de cómo entrenar NO van acá
(viven en la skill `manuel-training`); los pesos/rutinas vivos tampoco (van en `CURRENT_PLAN.md`).

## Atleta
- **Nombre:** Manuel
- **Edad:** 25
- **Altura / Peso:** 1.90 m / ~94 kg
- **Experiencia:** Advanced-intermediate. Entrena desde los 16 (9 años de base),
  3-4 años de entrenamiento estructurado. Se programa solo. Buen manejo del RPE.
- **Objetivo:** Hipertrofia + sobrecarga progresiva.
- **Equipamiento:** Gimnasio comercial.
- **Lesiones/limitaciones:** Ninguna activa. (Historial: fractura mano izquierda a
  principios de 2026 → bloque de vuelta post-lesión en mayo-junio 2026.)

## Schedule semanal
- **Lunes:** Workout A (gym)
- **Martes:** Fútbol
- **Miércoles:** Workout B (gym)
- **Jueves:** Fútbol
- **Viernes:** Workout A o B alternando (gym)
- **Sábado:** Partido de fútbol 7 (liga con amigos)
- **Domingo:** Extra (gym)

El split A/B alterna cada semana:
- **Semana impar:** Lun A / Mié B / Vie A / Dom Extra
- **Semana par:** Lun B / Mié A / Vie B / Dom Extra

## Recuperación y contexto
- **Sueño:** 7.5+ hs consistentes. Llega bien recuperado al Extra del domingo.
- **Suplementación:** 5 g de creatina monohidrato diarios (consistente).
- **Nutrición:** target **170-190 g de proteína/día** (peso × 1.9). **⛔ Sin whey ni barritas
  proteicas — le disparan acné.** Detalle completo en `NUTRITION.md`.
- **Trabajo:** Desde casa, 8-10 hs/día sentado.
- **Receso de fútbol:** todo diciembre 2026 sin jugar; vuelta estimada a mediados de enero 2027.
  Durante el receso, martes = intervalos corriendo y jueves = caminata inclinada (piques en enero).
  El detalle vive en la sección "Cardio" de `CURRENT_PLAN.md`.
- **Capacidad aeróbica (dicho por Manuel el 13/12/2026):** en el fútbol 7 se ahoga mucho; mete un par
  de piques y no puede más. Quiere mejorarlo y también verse mejor para el verano.
- **Fútbol 3×/semana** (martes, jueves, sábado) → cubre el volumen de tren inferior.
  NO se programa pierna en el gym salvo Leg Extension en superset.

## Wearable y apps (desde 24/10/2026)
- **Fitbit Air** (pulsera sin pantalla) → **Google Health** → **Bevel** (iPhone, integración
  directa con Google Health). Se usa para **sueño, HRV, FC en reposo y recovery**.
- **Hevy sigue siendo EL registro de entrenamiento** (recomendación del coach 24/10/2026,
  a confirmar por Manuel). Bevel tiene
  Strength Builder, pero no tiene RPE por serie (es feature request) y no hay forma de
  importar el historial de Hevy. Todo el sistema de progresión depende del RPE por serie.
- **Cómo se usa el dato del wearable:** solo como **contexto de recuperación** (sueño corto,
  HRV bajo baseline, recovery bajo → explica un RPE inflado; ver lección 4 del Meso 3). **No**
  decide progresiones y la FC/strain de la pulsera durante pesas no es confiable (la óptica de
  muñeca falla con flexión de muñeca y cambios bruscos de FC).
- **Cómo aparece una sesión de gym en Bevel (visto el 25/10/2026):** la Fitbit Air la detecta
  sola → Google Health → Bevel como "Traditional Strength Training" con duración, FC media,
  kcal y strain. Bevel la muestra **"Muscular 0% / Cardio 100%"** y "Muscle Breakdown: No Data":
  es esperable, porque solo tiene el pulso (el desglose muscular necesita registrar los
  ejercicios en Bevel y además es Pro). No se registra doble: el detalle por músculo lo hace el
  coach con Hevy. En Bevel conviene cargar el **Perceived Effort** (1-10) de la sesión.
- **Una sola fuente por sesión: la Fitbit.** El 25/10 Bevel mostró la sesión duplicada ("Workout
  Extra" de Hevy vía Apple Health + "Strength training" de la Fitbit vía Google Health). Se
  apagó la escritura de entrenamientos de **Hevy → Apple Health**; la sesión entra a Bevel solo
  por la Fitbit (auto-detección). Apple Watch: solo cronómetro, nunca un entrenamiento **de gym**.
- **Cardio con Apple Watch (visto el 15/12/2026):** los intervalos del martes los grabó como
  "Outdoor Run" con intervalos programados (calentamiento / work / recovery). Ese entrenamiento
  queda en Apple Health y es la fuente del registro de cardio. A confirmar: si Bevel lo muestra
  duplicado con la auto-detección de la Fitbit.

## Características conocidas del logging (NO son datos faltantes)
- **Carries sin RPE — por diseño, no es un hueco.** Los ejercicios time-based en Hevy
  (Suitcase Carry, OH Single Carry) NO permiten registrar RPE. Por lo tanto ningún
  carry tiene ni va a tener RPE. **No flaggear esto nunca como "dato faltante".** La
  autorregulación de carries se hace con **peso y duración (tiempo)**, no con RPE.
