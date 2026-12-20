# 03 · Ramas y Pull Requests

## Por qué no se trabaja sobre la rama principal

La rama `main` representa el estado publicable del proyecto. Si cada persona
escribiera directamente sobre ella, cualquier trabajo a medias quedaría
inmediatamente expuesto al resto del equipo y, en un entorno real, a producción.
Por eso el trabajo se hace en ramas independientes y `main` solo se modifica a
través de cambios revisados.

## Crear una rama de trabajo

```bash
git checkout main
git pull origin main
git checkout -b feature-nombre
```

`git checkout -b` crea la rama y se sitúa en ella en un solo paso. Partir
siempre de `main` actualizada evita arrastrar conflictos innecesarios.

## Publicar la rama

```bash
git push -u origin feature-nombre
```

La opción `-u` deja la rama local vinculada a la remota, de modo que los
siguientes `git push` y `git pull` ya no necesitan argumentos.

## La Pull Request como punto de control

Una Pull Request propone integrar una rama en otra y, sobre todo, abre el
espacio donde se revisa el cambio antes de que entre. En ella quedan
registrados:

- el conjunto de commits y el diff resultante,
- los comentarios del revisor sobre líneas concretas,
- las respuestas del autor y los commits de corrección,
- y la aprobación final.

Esa conversación es trazabilidad: meses después se puede saber quién cambió
qué, por qué y quién lo autorizó.

## Protección de la rama principal

En GitHub se configura desde *Settings › Branches*. Las reglas que usamos aquí:

- requerir Pull Request para modificar `main`,
- requerir al menos una aprobación,
- requerir que la rama esté actualizada antes del merge,
- y no permitir que los administradores se salten las reglas anteriores.

La última es la que convierte la protección en real: sin ella, el propietario
del repositorio puede seguir haciendo `push` directo.
