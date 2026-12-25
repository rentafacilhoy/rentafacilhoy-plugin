---
name: comparar
description: "This skill should be used when the user wants to compare 2 or 3 RentaFácilHoy listings side by side and understand the differences. Trigger phrases include \"compara estos anuncios\", \"compara la 1 y la 3\", \"cuál me conviene más\", \"diferencias entre estas casas\", \"compare these listings\", or when the user pastes several rentafacilhoy.com links or RFH- codes.\n"
metadata:
  version: "0.1.0"
---

# Comparar anuncios de RentaFácilHoy

Leer primero `references/datos-y-reglas.md`: contiene las reglas obligatorias y las particularidades del catálogo.

## 1. Identificar los anuncios

- Aceptar números de una lista previa, códigos `RFH-…`, o enlaces `rentafacilhoy.com/l/RFH-…` (extraer el código).
- Con uno solo, pedir otro u ofrecer buscar similares. Con más de 3, pedir que elija 3.
- Llamar a `get_listing` para **cada** anuncio, aunque ya aparezca en la conversación: el precio pudo cambiar.
- Si responde `not_found`, decir que ese anuncio ya no está disponible y seguir con los demás.

## 2. Tabla

Una columna por anuncio. Primeras filas siempre: precio (moneda y período), ubicación, fecha de publicación. Luego, según el tipo:

- **Propiedades:** alquiler o venta, habitaciones, baños, área, amueblado, parqueo, servicios, amenidades.
- **Vehículos:** marca y modelo, año, kilometraje, transmisión, combustible, estado.
- **Servicios:** qué incluye, zona, experiencia, garantía.
- **Empleos:** puesto, modalidad, requisitos, pago.
- **Eventos:** fecha, lugar, qué incluye.
- **Otros:** los datos que aparezcan en al menos un anuncio.

Última fila: enlace de cada anuncio.

Reglas de la tabla:
- Tomar los datos de los campos y, si faltan, de la descripción. Si no está en ninguno: "No indicado".
- `furnished: false` y `parking: 0` pueden significar que el vendedor no lo llenó. Escribir "No indicado", salvo que la descripción lo confirme.
- Omitir filas en que todos digan "No indicado".
- No comparar números en monedas o períodos distintos sin avisarlo. Alquiler y venta no son comparables por precio: decirlo.

## 3. Explicar

Después de la tabla, en pocas líneas:

1. Las 2 o 3 diferencias que más pesan para lo que el usuario busca.
2. A quién le conviene cada uno ("si prioriza espacio…"). Dar una recomendación solo si los datos la sostienen, y decir en qué se basa.
3. Qué conviene preguntar al vendedor: datos faltantes o contradictorios.

Cerrar ofreciendo guardar uno en favoritos o preparar el mensaje al vendedor.
