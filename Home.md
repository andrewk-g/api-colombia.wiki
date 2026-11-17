# Mini Portal de Colombia

Sitio web informativo sobre Colombia que consume la API pública [API Colombia](https://api-colombia.com/) con `fetch` y muestra los datos de forma dinámica en el DOM con JavaScript.

## Planteamientos elegidos

| Página | Planteamiento | Extra |
|---|---|---|
| `departamentos.html` | 1. Explorador de departamentos | Conteo de departamentos por región |
| `presidentes.html` | 4. Presidentes de Colombia | Ordenados por año |

`index.html` es la página de inicio. Las tres páginas se conectan con hipervínculos normales (`<a href>`) en el menú superior, sin eventos de JavaScript.

## Contenido de la wiki

- [[Departamentos]]: qué muestra la página y cómo se cuentan los departamentos por región.
- [[Presidentes]]: qué muestra la página, cómo se ordena y cómo se resolvieron las imágenes rotas.
- [[Estructura del proyecto|Estructura-del-proyecto]]: qué hace cada archivo.
- [[Carga y errores|Carga-y-errores]]: mensaje de carga y manejo de errores con `catch`.

## Cómo usarlo

1. Clona el repositorio:
   ```bash
   git clone https://github.com/andrewk-g/api-colombia.git
   ```
2. Abre `index.html` en el navegador, o sírvelo con la extensión **Live Server** de VS Code.
3. Navega entre **Departamentos** y **Presidentes** desde el menú.

Se necesita conexión a internet, porque los datos se piden a la API en cada carga.

## Tecnologías

- HTML5 semántico
- CSS3 (Grid, Flexbox, variables CSS, diseño responsive)
- JavaScript (`fetch`, `async/await`, `Promise.all`)

## Estudiante

Camilo Andres Gonzalez Cespedes
