# SpiderGym

Proyecto de LMSGI de Alex Olmos Bonastre. SpiderGym es una idea de gimnasio en el que cada máquina tiene una ficha para consultar sus ejercicios.

[Abrir SpiderGym en GitHub Pages](https://alex-developer-150624.github.io/SpiderGym/)

| Tema | Dónde verlo | Qué incluye |
| --- | --- | --- |
| 2 · Sitio HTML | [Inicio](index.html) | Presentación del proyecto y menú para moverse por la web. |
| 3 · Tablas | [Máquinas](maquinas.html) | Tabla con tres máquinas de ejemplo y enlace a la ficha de extensión de piernas. |
| 3 · Multimedia | [Galería](galeria.html) | Fotografías en tres tamaños y enlaces a los créditos. |
| 4 · Formularios | [Registro](formulario.html) | Prueba de correo, teléfono, mayoría de edad y contraseña. |

## Cómo funciona el registro

El navegador comprueba los cuatro campos. Si son válidos, el formulario usa GET para abrir una página de confirmación. GitHub Pages sirve archivos estáticos. Para procesar un POST y guardar cuentas haría falta un servidor de aplicación. En esta demo los campos tienen id para sus etiquetas y ninguno lleva name, así que sus valores, incluida la contraseña, se quedan fuera de la URL. Utiliza datos inventados.

[Ver el vídeo de la práctica 4.1](https://youtu.be/Rk2K2nUjWfE)

## Cómo actualizo la web

Trabajo en la rama `main`. GitHub Pages toma el archivo `index.html` de la raíz. Antes de editar, compruebo los cambios y traigo la última versión con `git pull --ff-only origin main`. Después de guardar un cambio en el inicio uso:

```sh
git diff -- index.html
git add index.html
git diff --cached
git commit -m "Actualizar el inicio de SpiderGym"
git push origin main
```

En la pestaña **Actions** se puede seguir la publicación. Cuando termina, abro el enlace de arriba y recargo para ver el cambio.

[Guion de la defensa de la quincena 6](docs/guion-quincena-6.txt) · [Uso de IA y comprobaciones](docs/registre_ia.md)
