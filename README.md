# Junior Full Stack Challenge – Barcelona District Resources

## Contexto

Queremos evaluar tu capacidad para construir una pequeña aplicación full stack que consuma, procese y visualice información pública.

El ejercicio simula un caso realista: integrar datos abiertos de Barcelona, enriquecerlos con una segunda fuente y mostrar el resultado en una interfaz sencilla.

No buscamos una solución perfecta ni un proyecto enterprise.
Buscamos ver si sabes construir algo útil de punta a punta con criterio técnico.

---

## Objetivo

Debes construir una aplicación con:

- **backend**
- **frontend**
- integración con al menos **una API pública externa**
- un pequeño proceso de **cruce/enriquecimiento de datos**

La aplicación debe permitir explorar **equipamientos públicos de Barcelona** enriquecidos con información del **distrito** al que pertenecen.

---

## Tiempo esperado

La prueba está pensada para que una persona con conocimientos básicos reales pueda resolver una versión correcta en **unas 4 horas**.

No hace falta hacer más.
Preferimos una solución sencilla, funcional y bien explicada antes que una incompleta demasiado ambiciosa.

---

## Restricciones de alcance

Para que la prueba sea acotada, usa exactamente estas fuentes:

### Fuente externa obligatoria
Usa el portal **Open Data BCN** para obtener un listado de equipamientos.

Puedes elegir **una** de estas opciones:

- bibliotecas
- mercados municipales
- centros cívicos
- museos
- equipamientos deportivos

> Recomendación: elige el dataset que te resulte más sencillo de consultar y procesar.

### Fuente local obligatoria
Debes usar el archivo local incluido en este repositorio:

- `data/district_indicators.json`

Este archivo contiene indicadores simplificados por distrito.

---

## Caso a resolver

Tu aplicación debe:

1. consultar una fuente real de Open Data BCN para obtener equipamientos
2. identificar a qué distrito pertenece cada equipamiento
3. cruzar cada equipamiento con `district_indicators.json`
4. exponer una API propia con los datos ya enriquecidos
5. mostrar el resultado en un frontend sencillo

---

## Cruce de datos esperado

Esta es la parte más importante del ejercicio.

No basta con mostrar el dataset tal cual.
Debes hacer un pequeño proceso de transformación.

### Cada recurso debe quedar enriquecido con al menos:

- id
- nombre
- categoría o tipo
- dirección o ubicación
- distrito
- coordenadas si existen
- población del distrito
- renta media del distrito
- recursos por cada 100.000 habitantes del distrito

### Dificultad esperada

Sabemos que no todos los datasets vienen iguales.
Por eso se valorará que:

- normalices nombres de distrito si hace falta
- manejes registros con campos faltantes
- documentes las decisiones que tomes

No hace falta resolver todos los casos del mundo.
Sí hace falta una lógica razonable.

---

## Backend

Puedes usar el stack que prefieras.
Por ejemplo:

- Node.js + Express
- Python + FastAPI

### Requisitos mínimos

Tu backend debe exponer como mínimo estos endpoints:

#### `GET /api/resources`
Devuelve el listado de equipamientos enriquecidos.

Cada elemento debe incluir, como mínimo, algo como esto:

```json
{
  "id": "123",
  "name": "Biblioteca Example",
  "category": "library",
  "address": "Carrer Exemple, 10",
  "district": "Gràcia",
  "latitude": 41.403,
  "longitude": 2.154,
  "districtPopulation": 123456,
  "districtAverageIncome": 24500,
  "resourcesPer100k": 8.91
}
```

#### Filtros mínimos en `GET /api/resources`
Implementa al menos **3 filtros útiles** entre estos posibles:

- `district`
- `search`
- `hasCoordinates=true|false`
- `category`
- `minIncome`

#### `GET /api/resources/:id`
Devuelve el detalle de un equipamiento.

#### `GET /api/stats`
Devuelve estadísticas simples, por ejemplo:

- total de recursos
- total por distrito
- total con coordenadas
- distrito con más recursos
- lista de recursos por cada 100.000 habitantes

### Requisitos técnicos mínimos del backend

- manejo básico de errores
- código comprensible
- instrucciones claras para arrancarlo

---

## Frontend

Puedes usar la tecnología que prefieras.
Por ejemplo:

- React
- Vue
- HTML/CSS/JavaScript

### Pantallas mínimas

#### Pantalla principal
Debe incluir:

- listado de equipamientos
- filtros
- estado de carga
- manejo básico de errores

#### Pantalla de detalle
Al seleccionar un elemento, debe mostrar su detalle.

### Requisitos mínimos de interfaz

- interfaz clara y usable
- no hace falta diseño avanzado
- se valorará que esté ordenada y sea fácil de entender

---

## Uso de IA

Puedes usar herramientas de IA durante la prueba.

No penalizaremos que uses IA.
Lo importante es:

- que entiendas lo que construyes
- que el resultado sea coherente
- que puedas explicar tus decisiones

Por eso, junto con la solución, debes incluir un archivo:

- `DECISIONS.md`

En ese archivo explica brevemente:

1. qué has implementado
2. qué fuente externa has elegido
3. cómo has hecho el cruce con los datos locales
4. qué problemas te has encontrado
5. qué decisiones técnicas has tomado
6. en qué te ha ayudado la IA
7. qué mejorarías con más tiempo

---

## Qué entregarnos

Tu entrega debe incluir:

- el código fuente completo
- un `README.md` con instrucciones de arranque
- un `DECISIONS.md`

Puedes entregarlo como:

- fork de este repositorio
- repositorio propio enlazado
- zip del proyecto

---

## Qué valoraremos

### Muy importante

- que funcione
- que se pueda ejecutar fácilmente
- que el cruce de datos tenga sentido
- que el backend esté mínimamente bien estructurado
- que el frontend sea claro
- que las decisiones estén bien explicadas

### También valoraremos

- código limpio
- nombres claros
- filtros útiles
- simplicidad
- manejo razonable de errores

### Bonus opcional

No es obligatorio, pero suma:

- tests básicos
- Docker
- cacheado simple de la fuente externa
- paginación
- ordenación
- mapa
- despliegue online

---

## Qué NO es necesario

No hace falta implementar:

- autenticación
- base de datos compleja
- diseño visual avanzado
- CI/CD
- arquitectura enterprise
- integración con muchas APIs

---

## Pistas

- empieza por probar la fuente externa y entender sus campos
- luego monta un backend mínimo que devuelva datos enriquecidos
- después añade filtros
- deja el frontend para cuando el backend ya funcione
- documenta cualquier simplificación que hagas

---

## Sugerencia de pasos

1. Elegir un dataset de Open Data BCN
2. Probar cómo obtener los datos desde tu código
3. Extraer nombre, dirección, distrito y coordenadas
4. Cruzar con `district_indicators.json`
5. Construir `/api/resources`
6. Construir `/api/stats`
7. Crear frontend con listado, filtros y detalle
8. Escribir `DECISIONS.md`

---

## Formato de salida esperado

Puedes usar como referencia el archivo:

- `docs/sample-response.json`

No tienes que devolver exactamente esos mismos datos, pero sí una estructura razonablemente parecida.

---

## Evaluación orientativa

### Backend – 8 puntos
- consumo e integración de datos: 3
- API propia funcional: 3
- filtros, estructura y errores básicos: 2

### Cruce de datos – 6 puntos
- lógica del enriquecimiento: 3
- tratamiento de inconsistencias: 2
- claridad de explicación: 1

### Frontend – 4 puntos
- listado + detalle: 2
- filtros y usabilidad: 2

### Calidad general – 2 puntos
- README y DECISIONS.md
- facilidad de ejecución

---

## Importante

No buscamos una solución perfecta.
Buscamos señales de que puedes construir una pequeña solución útil con criterio técnico.

Si algo no está completo, explícalo.
Una solución honesta, simple y bien cerrada vale más que una solución grande a medias.
