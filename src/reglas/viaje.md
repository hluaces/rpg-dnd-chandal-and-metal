---
layout: layouts/page.njk
title: "Sistema de Viaje"
---

La marcha hacia Sundabar no es un trámite. Cada día exige decisiones sobre tiempo, recursos y riesgo. Este documento recoge las reglas que gobiernan el desplazamiento del grupo.

## Estructura del día

Cada jornada tiene **24 horas**:

- **8 horas** de descanso largo obligatorio. Saltarlo tiene consecuencias.
- **16 horas** disponibles, divididas en **bloques de 4 horas**.

El grupo decide cómo asignar cada bloque.

## Actividades

<table>
  <thead>
    <tr>
      <th>Actividad</th>
      <th>Duración</th>
      <th>Efecto</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Viajar</strong></td>
      <td>Variable</td>
      <td>Avanzar una casilla en el mapa. El tiempo depende del terreno.</td>
    </tr>
    <tr>
      <td><strong>Explorar</strong></td>
      <td>4 horas</td>
      <td>Reconocer el entorno: rutas alternativas, emboscadas, puntos de interés.</td>
    </tr>
    <tr>
      <td><strong>Forrajear</strong></td>
      <td>4 horas</td>
      <td>Buscar comida o agua. Tirada de Supervivencia contra la CD del terreno.</td>
    </tr>
    <tr>
      <td><strong>Fabricar / Preparar</strong></td>
      <td>4 horas</td>
      <td>Reparar equipo, preparar trampas, trabajar alquimia, realizar rituales.</td>
    </tr>
    <tr>
      <td><strong>Descanso corto</strong></td>
      <td>4 horas</td>
      <td>Cuenta para el requisito de descanso largo.</td>
    </tr>
    <tr>
      <td><strong>Apretar paso</strong></td>
      <td>+8 horas</td>
      <td>Forzar la marcha más allá de las 16 horas. Cuesta <strong>1 nivel de cansancio</strong>. Tirada de Constitución CD 10+1 por hora extra.</td>
    </tr>
  </tbody>
</table>

## Terrenos

El viaje cruza cuatro tipos de terreno. Cada uno tiene distinta velocidad, dificultad de forrajeo y perfil de riesgo.

### Carretera

<table>
  <tbody>
    <tr><td><strong>Velocidad</strong></td><td>6 horas por casilla</td></tr>
    <tr><td><strong>Forrajeo — Comida</strong></td><td>CD 16</td></tr>
    <tr><td><strong>Forrajeo — Agua</strong></td><td>CD 13</td></tr>
    <tr><td><strong>Riesgo</strong></td><td>ALTO — patrullas, refugiados, batallas recientes</td></tr>
  </tbody>
</table>

Territorio controlado por la Orden y disputado por los orcos. Movimiento rápido pero exposición máxima: checkpoints, columnas de refugiados, campos de batalla recientes.

### Río

<table>
  <tbody>
    <tr><td><strong>Velocidad</strong></td><td>8 horas por casilla</td></tr>
    <tr><td><strong>Forrajeo — Comida</strong></td><td>CD 13</td></tr>
    <tr><td><strong>Forrajeo — Agua</strong></td><td>CD 8</td></tr>
    <tr><td><strong>Riesgo</strong></td><td>MEDIO — puentes disputados, criaturas fluviales, comercio ilegal</td></tr>
  </tbody>
</table>

Más lento que la carretera pero con acceso constante al agua. Puentes en disputa, fauna acuática y el comercio gris del río.

### Bosque

<table>
  <tbody>
    <tr><td><strong>Velocidad</strong></td><td>12 horas por casilla</td></tr>
    <tr><td><strong>Forrajeo — Comida</strong></td><td>CD 12</td></tr>
    <tr><td><strong>Forrajeo — Agua</strong></td><td>CD 14</td></tr>
    <tr><td><strong>Riesgo</strong></td><td>BAJO contra ejércitos · ALTO contra amenazas locales</td></tr>
  </tbody>
</table>

Movimiento lento y difícil de rastrear. Santuarios abandonados, refugiados ocultos, cazadores locales. Bueno para esquivar grandes fuerzas; malo si te encuentras con algo en la espesura.

### Montaña

<table>
  <tbody>
    <tr><td><strong>Velocidad</strong></td><td>12 horas por casilla</td></tr>
    <tr><td><strong>Forrajeo — Comida</strong></td><td>CD 15</td></tr>
    <tr><td><strong>Forrajeo — Agua</strong></td><td>CD 15</td></tr>
    <tr><td><strong>Riesgo</strong></td><td>BAJO contra ejércitos · ALTO contra terreno y fatiga</td></tr>
  </tbody>
</table>

Avance arduo con viento cortante y piedra que resuena. Buenas posiciones de vigilancia pero el terreno cobra su precio. El agua depende de arroyos de altitud.

## Forrajeo

Una tirada de **Supervivencia** contra la CD del terreno (ver tablas de cada terreno).

<table>
  <thead>
    <tr>
      <th>Resultado</th>
      <th>Efecto</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Éxito</strong></td>
      <td>1 ración (comida o agua) para 1 persona</td>
    </tr>
    <tr>
      <td><strong>Éxito por 5+</strong></td>
      <td>+1 ración adicional</td>
    </tr>
    <tr>
      <td><strong>Fallo por 5+</strong></td>
      <td>Tiempo perdido + complicación (ruido, rastro, caída, agua contaminada…)</td>
    </tr>
  </tbody>
</table>

## Cansancio

El cansancio se acumula por marchas forzadas, falta de alimento o agua, y otras circunstancias extremas. Los niveles son **acumulativos**.

<table>
  <thead>
    <tr>
      <th>Nivel</th>
      <th>Tiradas de d20</th>
      <th>Velocidad</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>−2</td><td>−1,5 m</td></tr>
    <tr><td>2</td><td>−4</td><td>−3 m</td></tr>
    <tr><td>3</td><td>−6</td><td>−4,5 m</td></tr>
    <tr><td>4</td><td>−8</td><td>−6 m</td></tr>
    <tr><td>5</td><td>−10</td><td>−7,5 m</td></tr>
    <tr><td><strong>6</strong></td><td colspan="2"><strong>Muerte</strong></td></tr>
  </tbody>
</table>

**Recuperación:** Completar un descanso largo reduce 1 nivel de cansancio.
