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
