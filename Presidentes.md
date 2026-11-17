# Presidentes de Colombia

Página: `presidentes.html` · Script: `js/presidentes.js`

## Endpoint

`GET /api/v1/President`: devuelve 53 registros.

## Qué muestra cada tarjeta

| Dato | Campo de la API |
|---|---|
| Nombre | `name` + `lastName` |
| Periodo | Años de `startPeriodDate` y `endPeriodDate` (si no hay fecha de fin, dice "Actualidad") |
| Partido político | `politicalParty` |
| Foto | `image` (ver abajo) |
| Año de inicio | Etiqueta azul sobre la foto |

## Extra: orden por año

Los presidentes se ordenan por la fecha de inicio de su periodo, del más antiguo (1886) al más reciente:

```js
presidentes.sort((a, b) => new Date(a.startPeriodDate) - new Date(b.startPeriodDate));
```

## Imágenes que no funcionaban

Varias fotos que trae la API no cargan. Se resolvieron en tres pasos, en la función `obtenerImagen`:

1. **Reemplazos manuales (error 404).** Diez fotos apuntan a archivos que ya no existen en Wikimedia. Se buscaron imágenes válidas en Wikimedia Commons y se guardaron por `id` en el objeto `IMAGENES_REEMPLAZO`.
2. **Miniaturas con tamaños no válidos (error 400).** Muchas URLs piden miniaturas de anchos poco comunes (por ejemplo `99px`) que Wikimedia ya no genera. El código cambia ese ancho a `330px`, que sí funciona.
3. **Imagen de respaldo.** Si la API no trae foto, o si la imagen falla dos veces, se muestra `img/sin-foto.svg` ("Foto no disponible").

Antes de usar la imagen de respaldo, la página reintenta una vez la carga a los 2 segundos (`manejarErrorImagen`). Así se evita que una foto válida se pierda cuando Wikimedia responde con error 429 por recibir muchas peticiones seguidas.

Cuatro registros no tienen una foto libre disponible y usan la imagen de respaldo: la Junta Militar de 1957, José Antonio Montalvo, Rafael Azuero Manchola e Indalecio Liévano Aguirre.

Las fotos se cargan con `loading="lazy"`, así que solo se descargan cuando están cerca de verse en pantalla.
