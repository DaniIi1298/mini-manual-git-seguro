# 02 · Claves SSH

## Por qué autenticarse con claves en lugar de contraseña

Para trabajar contra GitHub desde la línea de comandos hay dos caminos: HTTPS,
que pide usuario y token en cada operación, o SSH, que usa un par de claves
asimétricas.

Con SSH no se envía ningún secreto reutilizable en cada conexión: el servidor
guarda únicamente la clave pública y comprueba, mediante un reto criptográfico,
que quien se conecta posee la clave privada correspondiente.

## Generar el par de claves

```bash
ssh-keygen -t ed25519 -C "correo@ejemplo.com"
```

Se usa el algoritmo Ed25519 porque es el recomendado actualmente: genera claves
más cortas que RSA y con mejor seguridad. La opción `-C` añade un comentario
que sirve para identificar la clave después.

El comando pregunta dónde guardar el par de claves y permite protegerlo con una
*passphrase*. El resultado son dos archivos en `~/.ssh`:

- `id_ed25519`, la clave privada.
- `id_ed25519.pub`, la clave pública.

> **La clave privada no se comparte nunca.** No se envía por correo ni por chat,
> no se sube al repositorio y no se copia a equipos de terceros. Si se sospecha
> que ha quedado expuesta, se revoca la clave pública en GitHub y se genera un
> par nuevo. Lo único que se entrega a GitHub es el archivo `.pub`.

## Registrar la clave pública en GitHub

Se copia el contenido del archivo `.pub`:

```bash
cat ~/.ssh/id_ed25519.pub
```

Y se pega en *Settings › SSH and GPG keys › New SSH key*, eligiendo el tipo
*Authentication Key*.

## Usar SSH al clonar

```bash
git clone git@github.com:usuario/repositorio.git
```

Si un repositorio ya estaba clonado por HTTPS, se puede cambiar el remoto sin
volver a clonarlo:

```bash
git remote set-url origin git@github.com:usuario/repositorio.git
```
