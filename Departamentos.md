# Explorador de departamentos

Página: `departamentos.html` · Script: `js/departamentos.js`

## Endpoints

| Endpoint | Para qué se usa |
|---|---|
| `GET /api/v1/Department` | Lista de los 33 departamentos (32 departamentos + Bogotá D.C.) |
| `GET /api/v1/Region` | Nombres de las 6 regiones |

Cada departamento solo trae el número de su región (`regionId`), no el nombre. Por eso se piden los dos endpoints al mismo tiempo con `Promise.all` y se cruzan por `regionId`:

```js
const [departamentos, regiones] = await Promise.all([
  obtenerDatos("Department"),
  obtenerDatos("Region"),
]);
```

## Qué muestra cada tarjeta

| Dato | Campo de la API |
|---|---|
| Nombre | `name` |
| Región | `regionId` → nombre tomado de `/Region` |
| Población | `population` (con separador de miles) |
| Superficie | `surface` (en km²) |
| Descripción | `description` |

Los departamentos se ordenan alfabéticamente antes de mostrarse.

## Extra: departamentos por región

Antes del listado se muestra un resumen con cuántos departamentos tiene cada región, ordenado de mayor a menor:

| Región | Departamentos |
|---|---|
| Andina | 11 |
| Caribe | 7 |
| Amazonía | 6 |
| Orinoquía | 4 |
| Pacífico | 4 |
| Insular | 1 |

El conteo se calcula en el navegador recorriendo la lista de departamentos (función `crearResumenRegiones`), así que se actualiza solo si cambian los datos de la API.
