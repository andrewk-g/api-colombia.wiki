# Estructura del proyecto

```
├── index.html            # página de inicio
├── departamentos.html    # planteamiento 1
├── presidentes.html      # planteamiento 4
├── css/
│   └── styles.css        # estilos de las tres páginas
├── js/
│   ├── api.js            # funciones compartidas
│   ├── departamentos.js  # lógica de la página de departamentos
│   └── presidentes.js    # lógica de la página de presidentes
├── img/
│   └── sin-foto.svg      # imagen de respaldo
└── README.md
```

HTML, CSS y JavaScript están en archivos separados. Cada página HTML carga primero `js/api.js` y después su propio script.

## `js/api.js`

Funciones que usan las dos páginas:

| Función | Qué hace |
|---|---|
| `obtenerDatos(endpoint)` | Hace el `fetch` a la API y devuelve el JSON. Si la respuesta no es exitosa (`!respuesta.ok`), lanza un error. |
| `crearElemento(etiqueta, clase, texto)` | Crea un elemento del DOM con su clase y su texto. |
| `formatearNumero(valor)` | Formatea números con separador de miles (`es-CO`). |
| `mostrarCarga`, `mostrarError`, `ocultarEstado` | Manejan el mensaje de estado de la página (ver [[Carga y errores|Carga-y-errores]]). |

## Cómo se construye el DOM

Todo el contenido se crea con `document.createElement` y se le pone el texto con `textContent`. No se usa `innerHTML` con datos de la API, para que ningún texto que venga de ella se interprete como HTML.

Las tarjetas se agregan primero a un `DocumentFragment` y luego se insertan todas juntas en la página, en un solo paso.

## `css/styles.css`

- Colores definidos como variables CSS, con los tonos de la bandera (amarillo, azul y rojo).
- Diseño responsive con CSS Grid: las tarjetas se acomodan solas según el ancho de la pantalla, desde móvil (375 px) hasta escritorio.
- Foco visible para navegar con teclado y soporte para `prefers-reduced-motion`.
