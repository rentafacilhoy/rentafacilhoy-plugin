---
name: buscar
description: "This skill should be used when the user wants to find listings on RentaFácilHoy (rentafacilhoy.com) in Latin America or the US: homes to rent or buy, land, cars, motorcycles, services, jobs, products, hotels or events. Trigger phrases include \"busco apartamento en Managua\", \"casas en renta\", \"carros en venta\", \"necesito un plomero\", \"buscar empleo\", \"eventos en\", \"buscar en RentaFácilHoy\", \"find an apartment in\", \"cars for sale in\".\n"
metadata:
  version: "0.1.0"
---

# Buscar anuncios en RentaFácilHoy

Leer primero `references/datos-y-reglas.md`: contiene las reglas obligatorias y las particularidades del catálogo.

## 1. Reunir los datos

Se necesitan cuatro datos: **país, ciudad, presupuesto (con moneda) y tipo**.

- Tomar lo que el usuario ya dijo y preguntar solo lo que falta, todo en un único mensaje breve y en su idioma.
- Para propiedades, aclarar si es alquiler o compra. Para alquiler, el presupuesto es mensual salvo que diga otra cosa.
- Si no tiene preferencia de ciudad o presupuesto, continuar sin ese filtro. No insistir.
- No pedir presupuesto para empleos. Para servicios es opcional.

## 2. Buscar

| Busca | Herramienta |
|---|---|
| Casa, apartamento, habitación, terreno, local, oficina | `search_properties` (acepta `bedrooms`) |
| Auto, camioneta, moto | `search_vehicles` |
| Plomero, limpieza, clases, transporte, etc. | `search_services` |
| Empleo | `search_jobs` |
| Personas que ofrecen su trabajo | `search_listings` con `type: busco_empleo` |
| Artículos | `search_products` |
| Hotel o estadía corta | `search_hotels` |
| Evento | `search_events` |
| Gratis, trueque, religioso, perdido y encontrado | `search_listings` con el `type` correspondiente |
| Lo más nuevo | `recent_listings` |

1. Pasar `country` como identificador (tabla en las referencias), nunca el nombre con tildes o espacios.
2. Pasar `city` y, en `q`, solo una o dos palabras clave.
3. Aplicar `min_price`/`max_price` solo si presupuesto y anuncios comparten moneda: el filtro compara números sin mirar la moneda. Si el país mezcla monedas, buscar sin filtro de precio y descartar después.
4. Pedir hasta 20 resultados y seleccionar. Si `has_more` es verdadero y faltan buenas opciones, afinar la búsqueda. Solo `search_listings` acepta `page`.

## 3. Depurar

- Quitar anuncios de demostración y eventos pasados según las referencias.
- Quitar los que no corresponden a alquiler o compra según lo pedido. Los filtros no lo separan: revisar `price_period`, título y descripción.
- Verificar que la ubicación corresponda realmente a la ciudad pedida; la búsqueda puede devolver lugares cercanos. Separar esos bajo "Cerca de…".
- Ordenar por ajuste a lo pedido (ubicación, presupuesto, características, fecha reciente). `is_featured` e `is_pinned` son promoción: no usarlos como señal de calidad.
- Abrir con `get_listing` los finalistas cuando un dato decisivo no esté claro en el resumen.

## 4. Mostrar

Mostrar hasta 5 opciones, la mejor primero. Para cada una:

> **1. Título del anuncio**
> 💰 Precio con moneda y período · 📍 Ciudad, país
> Una frase sobre por qué encaja o qué le falta.
> [Ver anuncio](url)

- Usar el campo `url` tal cual llega. No construir enlaces.
- Conservar internamente el `id` (RFH-…) para comparar o contactar.
- Si hay menos de 5 buenas opciones, mostrar solo esas.
- Cerrar con una sola línea: ofrecer comparar 2 o 3, guardar una o escribir al vendedor.

## 5. Sin resultados

Decirlo claramente. Ampliar **un** criterio a la vez (quitar palabras clave, luego ciudad, luego presupuesto) y explicar qué se cambió. Si sigue vacío, decir que hoy no hay anuncios publicados de ese tipo ahí. Nunca rellenar con ejemplos ni con anuncios de otras páginas.
