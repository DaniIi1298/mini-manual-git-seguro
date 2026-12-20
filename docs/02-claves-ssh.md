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


## Verificar la conexión

Antes de clonar nada conviene comprobar que la autenticación funciona:

```bash
ssh -T git@github.com
```

La primera vez SSH pide confirmar la huella del servidor de GitHub, que queda
registrada en `~/.ssh/known_hosts`. Si todo es correcto, la respuesta es:

```
Hi <usuario>! You've successfully authenticated, but GitHub does not provide shell access.
```

Que avise de que no hay acceso a shell es lo esperado: GitHub solo usa SSH para
operaciones de Git, no para abrir sesiones remotas.

Si en su lugar aparece `Permission denied (publickey)`, lo habitual es que el
agente SSH no tenga cargada la clave:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```
```

---

## Comandos

```bash
git add docs/02-claves-ssh.md
git commit -m "Aclara que la clave privada no debe compartirse nunca"

git add docs/02-claves-ssh.md
git commit -m "Añade la verificación de la conexión con ssh -T"

git push




## Usar SSH al clonar

```bash
git clone git@github.com:usuario/repositorio.git
```

Si un repositorio ya estaba clonado por HTTPS, se puede cambiar el remoto sin
volver a clonarlo:

```bash
git remote set-url origin git@github.com:usuario/repositorio.git
```
