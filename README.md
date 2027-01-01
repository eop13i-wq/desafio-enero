# Desafío enero

Panel de una sola página para dos desafíos de enero de 2027: 10.000 pasos diarios y una actividad de mínimo 40 minutos al día. El que no cumple, paga.

## Archivos

- `index.html`: la página completa (HTML, CSS y JavaScript, sin compilación).
- `Bases_desafios_enero_2027.png`: resumen de las bases para compartir.
- `config/capacidades.json`: permisos que la página usa en Claude.
- `config/desafios.json`: opciones iniciales de cada desafío (colección `challenges`).

## Dónde funciona

El ingreso de usuarios, los registros y las capturas dependen de los servicios de artefactos de Claude (`db`, `user` y `assets`). Fuera de Claude, por ejemplo en GitHub Pages, la página abre y muestra el ejemplo y las bases, pero no permite ingresar ni guardar.

Para usarla fuera de Claude hay que reemplazar esas tres piezas por un servidor propio con autenticación, base de datos y almacenamiento de imágenes. Las llamadas están en la función `connect()` y en los guardados con `db.doc(...)` y `as.upload(...)`.

## Datos

Este repositorio no contiene nombres, registros ni capturas de participantes.

| Colección | Contenido |
|---|---|
| `people/<id>` | Nombre, reloj, desafíos y lo que paga si no cumple |
| `logs/<id>` | Pasos, minutos, deporte y respaldos de cada día |
| `reviews/<id>` | Respaldos objetados por quien organiza |
| `challenges/<id>` | Qué se paga, confirmación y pagos marcados |
