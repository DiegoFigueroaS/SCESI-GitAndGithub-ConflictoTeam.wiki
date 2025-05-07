# Flujo de trabajo Gitflow para el Proyecto

Este documento define el flujo de trabajo Gitflow que utilizaremos para mantener un desarrollo organizado, estable y escalable.

## Estructura de ramas

- `main`: Rama principal. Contiene siempre el código de producción estable.
- `develop`: Rama de integración y desarrollo continuo.

### Ramas auxiliares

- `feature/[número-de-tarea]/[descripción-kebab-case]`: Para el desarrollo de nuevas funcionalidades o tareas (usando la ID de Trello).
- `bugfix/[número-de-tarea]/[descripción-kebab-case]`: Para corregir errores encontrados en `develop`.
- `hotfix/[número-de-tarea]/[descripción-kebab-case]`: Para corregir errores críticos directamente en producción (`main`).
- `release/[versión]`: Para preparar versiones de producción.

## Convenciones de nombres

- Siempre usar `kebab-case` (minúsculas, palabras separadas por guiones) para la descripción de la rama.
- El número de tarea debe ser solo el número, sin prefijos como "id-".

**Ejemplos:**
- `feature/01/implement-modal-button`
- `bugfix/15/fix-login-error`
- `hotfix/20/hotfix-critical-payment-bug`

## Flujo de trabajo básico

1. **Crear una nueva funcionalidad**
   - Basarse en `develop`.
   - Crear una rama `feature/número/descripcion`.
   - Hacer commits frecuentes y descriptivos.
   - Hacer Pull Request (PR) a `develop` cuando esté terminado.

2. **Corrección de errores**
   - Errores en desarrollo: rama `bugfix/número/descripcion` desde `develop`.
   - Errores críticos en producción: rama `hotfix/número/descripcion` desde `main`.

3. **Preparar una versión para producción**
   - Crear rama `release/x.y.z` desde `develop`.
   - Corregir detalles finales, optimizar, documentar.
   - Merge en `main` y `develop`.
   - Taggear la versión en `main`.

4. **Merge y PR**
   - Siempre se trabaja a través de Pull Requests.
   - No merges directos a `main` o `develop`.

## Buenas prácticas

- **Commits**: Pequeños, descriptivos y en inglés.
- **Branch Naming**: Seguir estrictamente el formato.
- **PRs**: Revisados por al menos un compañero antes de aprobar.
- **Sin ramas huérfanas**: Borra ramas locales/remotas una vez mergeadas.

## Ejemplo rápido

```bash
# Crear una nueva funcionalidad
git checkout develop
git pull
git checkout -b feature/01/implement-modal-button

# Trabajar, trabajar...

git add .
git commit -m "Add modal button component"
git push origin feature/01/implement-modal-button

# Luego hacer Pull Request a develop
