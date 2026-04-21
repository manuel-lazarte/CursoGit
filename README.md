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
