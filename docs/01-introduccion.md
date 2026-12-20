# 01 · Introducción

## Qué es Git y qué problema resuelve

Git es un sistema de control de versiones distribuido. Guarda la historia
completa del proyecto en forma de instantáneas enlazadas entre sí, de manera que
en cualquier momento se puede saber qué cambió, cuándo, quién lo cambió y por
qué, y volver a un estado anterior si algo sale mal.

Que sea *distribuido* significa que cada persona tiene una copia completa del
repositorio, con todo su historial, y no solo una copia del último estado. Se
puede trabajar sin conexión y el repositorio remoto es un punto de encuentro,
no un único punto de fallo.

## Por qué importa en seguridad

En el contexto de la puesta en producción, Git no es solo una comodidad:

- **Trazabilidad.** Cada cambio queda firmado por un autor y con una fecha. Ante
  un incidente, el historial permite reconstruir qué se desplegó y cuándo.
- **Reversibilidad.** Si un cambio introduce un fallo o una vulnerabilidad, se
  puede revertir a un estado conocido en lugar de improvisar un parche.
- **Control de entrada.** Combinado con la protección de ramas y la revisión por
  pares, obliga a que nada llegue al código publicado sin que una segunda
  persona lo haya leído y aprobado.

## Conceptos mínimos

- **Repositorio**: el proyecto junto con todo su historial.
- **Commit**: una instantánea del proyecto con un mensaje que la describe.
- **Rama**: una línea de trabajo independiente dentro del mismo repositorio.
- **Remoto**: la copia alojada en un servidor, en nuestro caso GitHub.
- **Área de preparación** (*staging*): la zona intermedia donde se eligen qué
  cambios entran en el siguiente commit.

## Comandos básicos del día a día

```bash
git status                  # qué ha cambiado y qué está preparado
git diff                    # los cambios aún no preparados, línea a línea
git add archivo             # prepara un archivo para el siguiente commit
git commit -m "Mensaje"     # confirma los cambios preparados
git log --oneline --graph   # historial compacto, con la forma de las ramas
git pull origin main        # trae e integra los cambios del remoto
git push origin mi-rama     # publica la rama en el remoto
```

La pareja `git status` y `git diff` es la que más se usa: conviene ejecutarlas
siempre antes de un commit para no subir cambios a medias ni archivos que no
tocaban.
