#  Taller de Git: De Básico a Intermedio

**Duración:** 6 horas  
**Nivel:** Principiante → Intermedio  
**Objetivo:** Comprender el flujo de trabajo con Git, dominar los comandos principales y aprender a colaborar en proyectos reales.

---

##  Agenda del Taller

| Bloque | Tema | Duración | Objetivo |
|---------|------|-----------|-----------|
| 1 | Introducción a Git y primeros comandos | 2 hrs | Entender qué es Git, cómo se instala, y realizar las primeras operaciones. |
| 2 | Versionamiento y ramas (branching) | 2 hrs | Aprender a manejar versiones, crear ramas y fusionarlas. |
| 3 | Colaboración con GitHub y buenas prácticas | 2 hrs | Aprender a colaborar en equipo, resolver conflictos y usar GitHub profesionalmente. |

---

##  BLOQUE 1 – Introducción y primeros pasos

###  Objetivos
- Entender qué es Git y por qué se usa.  
- Crear tu primer repositorio local.  
- Versionar archivos y manejar commits.

---

###  Conceptos clave
- **Repositorio:** Carpeta donde Git guarda el historial de cambios.  
- **Commit:** Punto de guardado de los cambios.  
- **Branch (rama):** Línea de desarrollo independiente.  
- **Remote:** Repositorio en un servidor (GitHub, GitLab, etc.).  

---

###  Instalación

```bash
# Verificar instalación
git --version

# Configurar identidad
git config --global user.name "Tu Nombre"
git config --global user.email "tuemail@example.com"
```

---

###  Ejercicio 1: Crear tu primer repositorio

```bash
mkdir mi-primer-proyecto
cd mi-primer-proyecto
git init
```

Crea el archivo **index.html**:

```html
<!DOCTYPE html>
<html>
<head><title>Mi primer repo</title></head>
<body><h1>Hola Git!</h1></body>
</html>
```

Guarda tus cambios:

```bash
git add index.html
git commit -m "Primer commit: estructura básica HTML"
```

---

###  Ejercicio 2: Editar y guardar versiones

Edita el archivo:

```html
<p>Aprendiendo Git paso a paso.</p>
```

Guarda los cambios:

```bash
git add index.html
git commit -m "Agregué un párrafo de descripción"
```

Consulta el historial:

```bash
git log --oneline
```

---

###  Comandos clave – Nivel básico

| Comando | Descripción |
|----------|--------------|
| `git init` | Inicia un nuevo repositorio |
| `git status` | Muestra el estado actual |
| `git add <archivo>` | Agrega cambios al área de preparación |
| `git commit -m "mensaje"` | Guarda los cambios |
| `git log` | Muestra el historial de commits |
| `git diff` | Muestra diferencias entre versiones |
| `git config` | Configura usuario y correo |

---

##  BLOQUE 2 – Ramas, merging y manejo de versiones

###  Objetivos
- Crear y moverte entre ramas.  
- Combinar ramas (merge).  
- Resolver conflictos.

---

###  Ejercicio 3: Crear una rama y fusionarla

```bash
git branch nueva-seccion
git checkout nueva-seccion
```

Edita `index.html` y agrega:

```html
<h2>Sección nueva: Contacto</h2>
```

Guarda los cambios:

```bash
git add index.html
git commit -m "Agregada sección de contacto"
git checkout main
git merge nueva-seccion
git branch -d nueva-seccion
```

---

###  Ejercicio 4: Resolver conflictos

```bash
git checkout -b version-dos
# Editar una misma línea en index.html
git add .
git commit -m "Cambio en versión dos"

git checkout main
# Cambiar la misma línea en main
git add .
git commit -m "Cambio en versión principal"

git merge version-dos
```

Resolver manualmente el conflicto y confirmar:

```bash
git add index.html
git commit -m "Resuelto conflicto entre main y version-dos"
```

---

###  Comandos clave – Nivel intermedio

| Comando | Descripción |
|----------|--------------|
| `git branch` | Lista las ramas |
| `git checkout <rama>` | Cambia de rama |
| `git merge <rama>` | Fusiona ramas |
| `git log --graph --oneline` | Visualiza ramas gráficamente |
| `git stash` | Guarda temporalmente tus cambios |
| `git restore <archivo>` | Revierte cambios no confirmados |

---

##  BLOQUE 3 – Colaboración con GitHub

###  Objetivos
- Conectar repositorios remotos.  
- Subir (push) y traer (pull) cambios.  
- Trabajar en equipo con forks, pull requests y cherry-pick.

---

###  Ejercicio 5: Conectar con GitHub

1. Crea un nuevo repositorio en GitHub (sin README).  
2. Conéctalo con tu repositorio local:

```bash
git remote add origin https://github.com/tuusuario/mi-primer-proyecto.git
git branch -M main
git push -u origin main
```

---

###  Ejercicio 6: Colaboración básica

```bash
git clone https://github.com/compañero/proyecto.git
git checkout -b mi-aporte
# Hacer cambios y guardarlos
git add .
git commit -m "Agrego mi nombre al index"
git push origin mi-aporte
```

Luego abre un **Pull Request** en GitHub.

---

###  Ejercicio 7: Usar `git cherry-pick` (traer un commit específico)

A veces solo quieres aplicar **un commit puntual** de otra rama sin fusionar todo el historial.

```bash
# Ver commits disponibles
git log --oneline

# Copia el hash del commit que quieres (ejemplo: a1b2c3d)

# Cambia a la rama destino
git checkout main

# Aplica ese commit específico
git cherry-pick a1b2c3d
```

🔸 **Ejemplo práctico:**  
Imagina que en la rama `feature/header` hiciste un commit para corregir un error de ortografía.  
No quieres traer toda la rama, solo ese commit.

```bash
git checkout main
git cherry-pick 9f8e7d2
```

Esto aplicará únicamente ese cambio sobre `main` sin mezclar otros commits de la rama.

---

###  Comandos clave – Colaboración

| Comando | Descripción |
|----------|--------------|
| `git clone <url>` | Clona un repositorio remoto |
| `git remote -v` | Lista repositorios remotos |
| `git push origin <rama>` | Envía cambios al remoto |
| `git pull origin <rama>` | Trae cambios del remoto |
| `git fetch` | Actualiza referencias remotas |
| `git cherry-pick <hash>` | Aplica un commit específico en otra rama |
| `git rebase` | Reorganiza commits (avanzado) |

---

##  Buenas prácticas

✅ Escribe **mensajes de commit claros** (en presente, breves y descriptivos).  
✅ No hagas `commit` de archivos grandes o secretos (usa `.gitignore`).  
✅ Actualiza antes de hacer `push`:
```bash
git pull --rebase origin main
```
✅ Usa ramas por funcionalidad (`feature/login`, `bugfix/header`).  
✅ Haz **Pull Requests pequeños y frecuentes.**

---

##  Ejemplo de flujo real en equipo

```bash
# Crear una rama para nueva funcionalidad
git checkout -b feature/footer

# Editar y guardar cambios
git add .
git commit -m "Agregado footer responsivo"

# Subir rama al remoto
git push origin feature/footer

# Crear Pull Request en GitHub
```

---

##  Recursos adicionales
- [Pro Git Book (oficial, gratuito)](https://git-scm.com/book/es/v2)
- [Git Cheat Sheet de GitHub (PDF)](https://education.github.com/git-cheat-sheet-education.pdf)
- [Try Git online (interactivo)](https://try.github.io/)
