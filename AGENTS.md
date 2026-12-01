# AGENTS.md

Instrucciones para agentes de código que trabajen en este repositorio.

## Qué es

`awesome-webs-utiles` es una lista curada, en español, de webs útiles y gratis (o con plan gratis real) que funcionan en el navegador. La mantiene Fluye por la Web (https://fluyeporlaweb.com). Licencia MIT. La versión web con buscador está en https://fluyeporlaweb.com/webs/ y cada web puede tener su ficha en `https://fluyeporlaweb.com/webs/<id>/`.

## Ficheros

- `README.md`: la lista, el índice con el número de webs por categoría y las preguntas frecuentes.
- `CONTRIBUTING.md`: criterios de inclusión y formato exacto de línea. Síguelo siempre.
- `llms.txt`: resumen para modelos de lenguaje, con las mismas preguntas frecuentes en corto.
- `.github/workflows/link-check.yml`: comprobación semanal de enlaces.

## Al añadir o cambiar una web

1. Comprueba que cumple los criterios de `CONTRIBUTING.md` (funciona en el navegador, gratis de verdad, segura, dominio oficial).
2. Una línea por web, en su categoría y en orden alfabético.
3. Actualiza el número de la categoría en el índice.
4. Si la web tiene ficha en fluyeporlaweb.com, enlázala solo si la URL responde 200.
5. Si cambia una respuesta de las preguntas frecuentes, cámbiala también en `llms.txt`.

## No hagas

- No añadas precios, importes, patrocinios ni afirmaciones que no se puedan verificar.
- No inventes datos (límites, cifras de uso, estrellas).
- No cambies el orden de las categorías sin una propuesta previa.
- Contacto público único: fluyeporlaweb@gmail.com.
