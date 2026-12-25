# RentaFácilHoy

Busca, compara y contacta anuncios de [rentafacilhoy.com](https://rentafacilhoy.com): propiedades, autos, servicios, empleos, productos, hoteles y eventos en Latinoamérica.

## Skills

| Skill | Qué hace | Ejemplo |
|---|---|---|
| `buscar` | Pregunta país, ciudad, presupuesto y tipo; muestra hasta 5 opciones | "Busco apartamento en Managua" |
| `comparar` | Pone 2 o 3 anuncios lado a lado y explica las diferencias | "Compara la 1 y la 3" |
| `contactar` | Guarda favoritos y prepara el mensaje; lo envía solo con aprobación | "Escríbele al vendedor" |

## Conector

`https://mcp.rentafacilhoy.com/functions/v1/mcp-server`

Buscar y comparar no requiere cuenta. Guardar favoritos y escribir al vendedor requiere iniciar sesión en RentaFácilHoy. No hay claves ni variables que configurar.

## Reglas

- Responde en el idioma del usuario.
- Nunca inventa anuncios, precios ni disponibilidad.
- Avisa si un evento ya pasó o no indica fecha.
- Oculta anuncios de demostración.
- Muestra el precio original; las conversiones van marcadas como aproximadas.
- No muestra teléfonos publicados en las descripciones.

## Datos y privacidad

El plugin no ejecuta código en su computadora. Solo se comunica con el servidor de RentaFácilHoy (`mcp.rentafacilhoy.com`):

- Al buscar o comparar, envía los filtros de búsqueda y el código del anuncio.
- Al guardar un favorito, envía el código del anuncio, asociado a su cuenta.
- Al contactar a un vendedor, envía el mensaje que usted aprobó.

[Política de privacidad](https://rentafacilhoy.com/privacidad) · [Términos de uso](https://rentafacilhoy.com/terminos) · [Contacto](https://rentafacilhoy.com/contacto)

## English summary

Search, compare and contact sellers on RentaFácilHoy, a classifieds marketplace for Latin America and the US. Searching and comparing need no account. Saving favorites and messaging sellers require signing in, and a message is sent only after you approve its exact text.
