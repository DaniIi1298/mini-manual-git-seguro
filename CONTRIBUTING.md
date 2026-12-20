# Cómo contribuir a este manual

Estas son las normas de trabajo que seguimos en el repositorio. Están pensadas
para que la rama `main` esté siempre en un estado publicable.

## 1. No se trabaja sobre `main`

La rama `main` está protegida: no admite `push` directo, ni siquiera de los
administradores del repositorio. Todo cambio entra mediante una Pull Request
aprobada por la otra persona del equipo.

## 2. Una rama por aportación

Crea la rama a partir de `main` actualizada y nómbrala según lo que vas a hacer:

```bash
git checkout main
git pull origin main
git checkout -b feature-nombre-de-la-seccion
```

Prefijos que usamos:

- `feature-` para contenido nuevo del manual.
- `fix-` para correcciones.
- `chore-` para tareas de mantenimiento o estructura.

## 3. Commits pequeños y descriptivos

Un commit, un cambio. El mensaje se escribe en imperativo y en castellano,
empezando por mayúscula y sin punto final:

```
Añade sección de introducción
Corrige el enlace roto del índice
```

Antes de confirmar nada, revisa lo que vas a subir:

```bash
git status
git diff
```

## 4. Toda Pull Request se revisa

- Rellena la plantilla de Pull Request.
- El revisor comenta sobre líneas concretas desde *Files changed* y, cuando
  proceda, propone el cambio con un bloque `suggestion`.
- El autor responde a cada comentario y sube nuevos commits con las
  correcciones; no se fuerza el historial de una rama en revisión.
- El merge lo hace el autor, solo después de la aprobación.

## 5. Conflictos

Si GitHub detecta un conflicto, se resuelve en local y se comprueba el
resultado antes de volver a publicarlo:

```bash
git pull origin main
# resolver el conflicto en el editor y quitar los marcadores
git add .
git commit -m "Resuelve conflicto con main"
git push
```

Ante la duda sobre qué versión conservar, se habla con la otra persona en lugar
de descartar su trabajo.
