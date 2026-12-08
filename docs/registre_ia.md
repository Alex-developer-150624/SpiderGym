# Uso de IA en la práctica 4.2

Itinerario A del enunciado, con Git y el control de código fuente de VS Code. El asistente utilizado fue Codex. La petición fue continuar SpiderGym desde la quincena anterior, comprobar el enunciado en Aules, preparar la publicación y escribir un guion sencillo. Codex ayudó a modificar los archivos, revisar las rutas y preparar la prueba del formulario.

| Comando | Qué hay que comprobar |
| --- | --- |
| `git status -sb` | Que estamos en main y que los cambios pertenecen a la práctica. |
| `git pull --ff-only origin main` | Que el proyecto local tiene la última versión. En este caso había una actualización del README de la práctica 4.1 en GitHub. |
| `git diff` y `git diff --cached` | El primero enseña los cambios sin preparar. El segundo enseña exactamente lo que se guardará en el siguiente commit. |
| `git add index.html` | Que solo se prepara el archivo que queremos enseñar en la prueba de sincronización. |
| `git commit -m "Actualizar el pie del inicio"` | Que el mensaje identifica el cambio realizado. El commit queda en el ordenador. |
| `git push origin main` | Que origin apunta a Alex-developer-150624/SpiderGym. Después se revisa el commit en GitHub y su despliegue en Actions. |

Para revisar una ruta comparo letra por letra el enlace del HTML con el nombre del archivo. Para revisar el formulario intento enviarlo vacío y después con datos inventados válidos. La última prueba es abrir la página de confirmación y mirar la barra de direcciones: el correo y la contraseña deben quedar fuera de ella.
