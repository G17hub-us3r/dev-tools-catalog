# Guía Rápida de Tips de Git

## 1. Creación y cambio seguro de ramas
- Crear y cambiar a una nueva rama: `git switch -c feat/nombre-tarea`
- Regresar a la rama principal: `git switch main`

## 2. Visualización del historial con grafo
- Ver commits y ramificaciones en terminal: `git log --oneline --graph --all`

## 3. Limpieza tras fusión
- Borrar rama local ya fusionada: `git branch -d feat/nombre-tarea`
- Borrar rama remota: `git push origin --delete feat/nombre-tarea`

## 4. Sincronización de Fork con Upstream
- Descargar cambios sin modificar tu rama actual: `git fetch upstream`
- Fusionar los cambios en tu `main` local: `git merge upstream/main`
- Subir `main` actualizado a tu fork: `git push origin main`

Autor: **Alvaro Becerra** (`@G17hub-us3r`)
