# Punto de partida y resultados en el ICFES

Análisis propio.

**Objetivo:** ver si el puntaje del ICFES (Saber 11) se relaciona con el hogar del que viene cada estudiante.

**Datos:** Resultados únicos Saber 11 del ICFES, portal de datos abiertos de Colombia ([datos.gov.co](https://www.datos.gov.co/d/kgxf-xxbe)).

**Periodo:** 2022-2 (calendario A). 532.944 estudiantes.

**Variables:**
- Puntaje global (0 a 500)
- Educación de la mamá
- Estrato de la vivienda

**Limpieza:** cada estudiante aparece dos veces en la base, así que los conteos se dividen entre 2.

**Qué se calculó:**
- Puntaje promedio por nivel de educación de la mamá y por estrato.
- Porcentaje de cada grupo que llega al 10% con mejor puntaje del país (321 puntos o más).
- Desde qué puntaje empieza el 10% mejor dentro de cada grupo.
- Cuántos estudiantes de estrato 1 llegan al 1% con mejor puntaje del país (369 o más).

## Resultados

| Educación de la mamá | Estudiantes | Promedio | % en el top 10% |
|---|---|---|---|
| Ninguna | 10.261 | 211,2 | 1,3 |
| Primaria incompleta | 62.890 | 228,9 | 2,7 |
| Primaria completa | 42.131 | 233,4 | 3,9 |
| Bachillerato incompleto | 69.891 | 238,8 | 4,7 |
| Bachillerato completo | 143.774 | 249,4 | 8,0 |
| Técnica o tecnológica | 52.309 | 268,0 | 14,9 |
| Profesional | 62.347 | 278,4 | 23,9 |
| Posgrado | 11.378 | 307,5 | 46,5 |

| Estrato | Estudiantes | Promedio | % en el top 10% |
|---|---|---|---|
| 1 | 146.348 | 242,0 | 5,9 |
| 2 | 180.173 | 253,7 | 9,7 |
| 3 | 110.298 | 263,2 | 15,3 |
| 4 | 28.096 | 267,4 | 23,6 |

![Puntaje promedio según la educación de la mamá](promedio_mama.png)

- El promedio sube en cada nivel de educación de la mamá.
- El 10% mejor de los hijos de mamás sin estudios empieza en 270 puntos. El promedio de los hijos de mamás profesionales es 278.

![Cuántos quedan en el top 10%](cien_vs_cien.png)

![El mejor de un grupo vs. el promedio del otro](mejor_vs_promedio.png)

- 596 estudiantes de estrato 1 llegaron al top 1% del país (1 de cada 246).

## Papá vs. mamá

Análisis aparte en [educacion_padres.ipynb](educacion_padres.ipynb), con los mismos datos de 2022-2.

![Puntaje promedio por nivel: mamá vs. papá](papas_vs_mama_promedio.png)

Si se mira cada uno por separado, el papá queda arriba en casi todos los niveles (entre 2 y 5 puntos más).

Pero en estos datos las mamás tienen más estudios que los papás: 23,6% completó técnica, profesional o posgrado, frente a 17,3% de los papás. Hay 144.688 hogares donde la mamá estudió más que el papá y 81.717 donde pasa al revés.

Cuando se comparan los mismos dos niveles cambiando quién tiene el mayor, suele pasar lo contrario. En 19 de las 22 combinaciones con al menos 500 estudiantes en cada lado, el promedio es más alto si el nivel mayor es el de la mamá.

![Cuando uno tiene más estudios que el otro](papas_mismos_pares.png)

La excepción más clara está arriba: en posgrado con profesional gana por poco cuando el papá tiene posgrado (319,0 frente a 316,5).

El detalle completo (incluidas las respuestas "No sabe" y "No Aplica", los 22 pares y la tabla mamá × papá) está en el notebook.

## Limitaciones

- Es una relación, no una causa. La educación de la mamá viene acompañada de otras cosas: ingresos, tiempo, tipo de colegio.
- El estrato y la educación de los padres los reporta el mismo estudiante.
- Es un solo periodo.
- Estratos 5 y 6 no se incluyeron: son pocos estudiantes y los datos se ven inconsistentes.
- Se usó la educación de la mamá porque es la variable más completa. Para el papá, 8 de cada 100 estudiantes responden "No sabe" o "No aplica"; para la mamá, 3 de cada 100.

## Próximos análisis

Algunas ideas, varias salieron de los comentarios del video:

- ~~Comparar la educación del papá con la de la mamá.~~ Listo en [educacion_padres.ipynb](educacion_padres.ipynb).
- Rural vs. urbano, y diferencias por departamento.
- Colegio público vs. privado dentro del mismo estrato.
- Acceso a internet y computador en la casa.
- Repetir el análisis con otros años para ver si la brecha cambia.
- Valor agregado: comparar el Saber 11 con el Saber Pro de los mismos estudiantes, para medir cuánto avanza cada uno y no solo dónde termina.
- Deserción universitaria y sus causas.

## Cómo correrlo

```
pip install -r requirements.txt
jupyter notebook analisis_icfes.ipynb
jupyter notebook educacion_padres.ipynb
```

También se puede abrir en Google Colab.

Isabella Guzmán · [@my.healthyday](https://www.instagram.com/my.healthyday/)
