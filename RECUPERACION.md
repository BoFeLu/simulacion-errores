# Recuperación de archivo eliminado

Simulé un borrado accidental del archivo `errores.sh`.
Usé `git reflog` y `git checkout` para recuperar el archivo.

## Pasos:
1. Creé el archivo y lo comiteé.
2. Lo borré y comiteé el error.
3. Ejecuté `git reflog` para encontrar el commit anterior.
4. Recuperé el archivo con:
   git checkout <hash> -- errores.sh

## Aprendizaje:
Aprendí a recuperar archivos borrados en Git sin perder trabajo.
