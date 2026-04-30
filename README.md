# Curso SCESI - GIT y GitHub | Postulación 2026

Repositorio personal con resúmenes de cada clase del curso de Git y GitHub de la **Fase 2 de Postulación a SCESI 2026**.

---

## Clase 1 - Introducción a GIT

En esta primera clase se vio qué es **Git** y cómo nació. Git es un **Sistema de Control de Versiones Distribuido (VCS)** que nos permite guardar archivos y sus versiones a lo largo del tiempo de manera local.

**¿Cómo nació?** Linus Torvalds (creador de Linux) usaba BitKeeper para gestionar el kernel junto con sus colaboradores. Cuando BitKeeper revocó el acceso gratuito, Linus decidió crear su propio sistema y en apenas 2 a 3 semanas nació Git.

**Instalación:** se descarga desde https://git-scm.com/install/ siguiendo los pasos según el sistema operativo. Para verificar:

```bash
git --version
```

**Configuraciones básicas globales:**

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@correo.com"
git config --global core.autocrlf true
```

**Archivos que todo repositorio debería tener:**
- `README.md` - Documentación del proyecto.
- `.gitignore` - Archivos y carpetas que Git debe ignorar.

---

## Clase 2 - Estados y Commits

Esta clase se enfocó en los **3 estados de Git**:

1. **Directorio de Trabajo (Modificado):** archivos `Untracked` (recién creados) o `Modified` (modificados respecto a una versión previa).
2. **Stage Area (Preparado):** área de espera donde le decimos a Git qué archivos queremos guardar en el siguiente commit.
3. **Repositorio Local (Confirmado):** el historial. Aquí los cambios ya tienen un ID (hash).

**Comandos principales:**

```bash
git add <archivo>
git add .
git restore <archivo>
git restore --staged <archivo>
git commit -m "mensaje"
git reset --soft HEAD~1
```

### Buenas prácticas con commits

- **Commits atómicos:** un único cambio lógico, pequeño y completo por commit.
- Cada commit debe dejar al proyecto en un estado funcional.

**Buenos mensajes de commit:**
1. Verbos imperativos en inglés: `Add`, `Change`, `Fix`, `Remove`.
2. Sin punto final.
3. Máximo 50 caracteres en el título.
4. Prefijos semánticos: `feat:`, `fix:`, `perf:`, `build:`, `ci:`, `docs:`, `refactor:`, `style:`, `test:`.

Ejemplo: `git commit -m "feat: Add new search feature"`

---

## Clase 3 - GitHub y SSH

**¿Qué es GitHub?** Plataforma en la nube y red social para desarrolladores que permite alojar y colaborar en proyectos usando Git.

**Git vs GitHub:** Git es el sistema de control de versiones local. GitHub es el servidor donde se almacenan y comparten los repositorios. **No son lo mismo.**

### SSH vs HTTPS

- **HTTPS:** pide autenticación cada vez que se sube algo.
- **SSH:** se configura una sola vez y deja de pedir credenciales.

**Lo recomendable es siempre usar SSH.**

### Configuración de SSH

```bash
ssh-keygen -t ed25519 -C "tu-correo@email.com"
cat ~/.ssh/id_ed25519.pub
# Pegar la llave en GitHub: Settings → SSH and GPG Keys → New SSH Key
ssh -T git@github.com
```

### Conectar y clonar repositorios

```bash
git remote add origin git@github.com:TuUser/TuRepo.git
git branch -M main
git push -u origin main

# Clonar:
git clone "git@github.com:TuUser/TuRepo.git"

# Cambiar URL del remoto:
git remote set-url origin "git@github.com:TuUser/TuRepo.git"
git remote -v
```

### Subir y bajar cambios

```bash
git push origin <rama>
git pull origin <rama>
```

---

## Clase 4 - Ramas y Gitflow Básico

Las **ramas** son una bifurcación del estado del código que crea un camino paralelo de desarrollo.

### Comandos `git branch`

```bash
git branch
git branch <rama>
git branch -D <rama>
```

### `git checkout` enfocado en ramas

```bash
git checkout <rama>
git checkout -b <rama>
```

### `git checkout` vs `git switch`

`git checkout` es multipropósito (ramas, commits, archivos) pero puede dejarte en *Detached HEAD*. Desde Git 2.23 (2019) existe `git switch`, especializado solo en ramas y más seguro.

### Gitflow Básico

Flujo de trabajo que ordena el manejo de ramas y versiones.

**Ramas principales:**
- **main:** código en producción.
- **develop:** preproducción. Donde más se trabaja en el día a día.

**Ramas de apoyo:**

| Rama | Nace de | Muere en | Propósito |
|------|---------|----------|-----------|
| `develop` | `main` | Jamás (es eterna) | Día a día del equipo |
| `feature/*` | `develop` | `develop` | Una tarea específica |
| `release/*` | `develop` | `main` y `develop` | Pulir la versión final |
| `hotfix/*` | `main` | `main` y `develop` | Arreglar producción |

**Ejemplos de nombres:**
- `feature/add-search-bar`
- `release/v1.0.0`
- `hotfix/login-authentication-error`

---

## Clase 5 - Remote, SSH Múltiple y Checkout

### `git remote`

```bash
git remote -v
git remote add <apodo> "url"
git remote set-url <apodo> "url"
```

### Múltiples SSH

Si tenemos más de una cuenta de GitHub necesitamos llaves separadas. Cada cuenta necesita su propio túnel.

**Paso 1 - Generar nueva llave:**

```bash
ssh-keygen -t ed25519 -C "micorreo@gmail.com" -f ~/.ssh/id_miname
```

**Paso 2 - Crear `~/.ssh/config`:**

```
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519

Host github-miname
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_miname
```

**Paso 3 - Verificar:**

```bash
ssh -T git@github-miname
git clone git@github-miname:usuario/repo.git
```

### Configuraciones locales

Sin `--global`, aplican solo al repo actual:

```bash
git config user.name "Mi nuevo Name"
git config user.email "micorreo@gmail.com"
```

### `git checkout` y Detached HEAD

`git checkout` mueve el HEAD a un commit o rama. Cuando el HEAD apunta a un commit (no a una rama) entras en *Detached HEAD*: puedes ver y experimentar, pero los cambios se pierden si no creas una rama nueva.

```bash
git checkout <hash_antiguo>
git checkout <rama>
git checkout <hash_commit_creado>
git checkout -b rama_nueva
```

**Buenas prácticas:**
- Limpia tu directorio antes de viajar al pasado.
- No te quedes mucho tiempo en Detached HEAD.
- Úsalo para aprender de proyectos grandes.

---

## Clase 6 - Merge, Fetch, Pull y Push

### `git merge`

Fusiona ramas. La flag `--no-ff` (no fast forward) preserva el historial de ramas y fuerza un commit de merge.

### `git fetch`

Verifica si hubo cambios en el remoto. Solo avisa, no aplica.

### `git pull`

Trae los cambios del remoto y los aplica:

```bash
git pull origin <rama>
```

### `git push`

Sube los commits locales:

```bash
git push origin <rama>
git push -u origin <rama>   # primera vez
```

### Flujo de trabajo (sin PRs)

```bash
git checkout develop
git fetch
git pull origin develop
git checkout rama        # -b si la estás creando
git merge develop        # si hubo cambios en develop
# trabajas
git push origin rama     # -u la primera vez

git checkout develop
git fetch
git pull origin develop
git merge --no-ff rama
# resolver conflictos si hay
git add .
git commit
git branch -D rama
git push origin develop
```

---

## Clase 7 - Pull Requests y Protección del Repositorio

### ¿Qué es un Pull Request?

Forma profesional de trabajar con Git/GitHub. Es una solicitud que permite revisar qué se quiere mergear antes de aplicarlo.

### ¿Cómo crear un PR?

1. `git push origin rama`
2. Ir a GitHub y seguir el flujo de Create Pull Request.

### Flujo con Pull Requests

```bash
git checkout develop
git fetch
git pull origin develop
git checkout rama        # -b si la creas
git merge develop
# trabajas
git push origin rama

git checkout develop
git fetch
git checkout rama
git merge develop        # si hubo cambios
git add .
git commit
git push origin rama
# Crear PR desde GitHub
```

### ¿Por qué usar PRs?

Por **seguridad**. Que cualquiera pueda mergear sin revisión es riesgoso. Los PRs:
- Fuerzan la revisión del equipo.
- Limitan la colaboración descontrolada.
- Obligan al debate.
- Permiten oponerse a cambios o sugerir mejoras.

### Proteger el repositorio

Para limitar realmente la colaboración hay que configurar reglas de protección de rama desde GitHub: **Settings → Branches → Branch protection rules**.

---

## Clase 8 - Contribuir a Open Source desde la CLI

Tutorial práctico para contribuir a un repositorio abierto sin ser colaborador invitado, siguiendo el flujo **Fork → Clone → Branch → Commit → Push → Pull Request**.

### Contexto inicial

Git instalado y cuenta vinculada con SSH. El primer paso es hacer **Fork** desde GitHub para tener una copia personal del repo.

### Paso 1 - Clonar el fork

```bash
git clone https://github.com/tu-usuario/scesi-landing-page.git
cd scesi-landing-page
```

### Paso 2 - Crear una rama nueva

Nunca trabajar directamente en `main`:

```bash
git checkout -b docs/ejemplo-video
```

### Paso 3 - Realizar el cambio

Abrir el editor, modificar el archivo (ej: agregar una línea al `README.md`) y guardar.

### Paso 4 - Add y Commit

```bash
git add .
git commit -m "docs: agrega nota de ejemplo en el README"
```

### Paso 5 - Push a GitHub

```bash
git push -u origin docs/ejemplo-video
```

### Paso 6 - Crear el Pull Request

Git devuelve un enlace en la terminal. Al hacer clic, GitHub abre **Create Pull Request** para que los dueños del proyecto revisen y aprueben (o rechacen) la contribución.

---

## Conclusión

Con estas 8 clases queda cubierto todo el ciclo profesional con Git y GitHub: desde conceptos base, estados y commits, conexión con SSH, manejo de ramas con Gitflow, sincronización con remoto, Pull Requests y finalmente cómo contribuir a Open Source.
