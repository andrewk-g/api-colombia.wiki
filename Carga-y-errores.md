# Carga y errores

Cada página tiene un párrafo de estado vacío en el HTML:

```html
<p id="estado" class="status" role="status" aria-live="polite"></p>
```

`role="status"` y `aria-live="polite"` hacen que los lectores de pantalla anuncien los cambios del mensaje.

## Flujo

```js
async function cargarPresidentes() {
  mostrarCarga(estado, "Cargando presidentes…");

  try {
    const presidentes = await obtenerDatos("President");
    // ...ordenar y construir las tarjetas...
    ocultarEstado(estado);
  } catch (error) {
    mostrarError(estado, error);
  }
}
```

1. **Carga:** antes de pedir los datos se muestra "Cargando…" con un indicador giratorio.
2. **Éxito:** cuando llegan los datos y se dibujan las tarjetas, el mensaje se oculta.
3. **Error:** si falla la conexión, o si la API responde con un estado de error (por ejemplo 500), `obtenerDatos` lanza un error. El `catch` lo atrapa y muestra en rojo: *"No fue posible cargar la información. Revisa tu conexión e intenta recargar la página."* El detalle técnico del error queda en la consola del navegador.

La página de departamentos funciona igual. Como pide dos endpoints con `Promise.all`, si cualquiera de los dos falla se muestra el mismo mensaje de error.

## Cómo probar el error

1. Abre la página con las herramientas de desarrollador del navegador (F12).
2. En la pestaña **Network**, cambia "No throttling" por **Offline**.
3. Recarga la página: aparecerá el mensaje de error.
