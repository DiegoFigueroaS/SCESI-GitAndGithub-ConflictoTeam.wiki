# Flujo de trabajo Gitflow para el Proyecto

Este documento define el flujo de trabajo Gitflow que utilizaremos para mantener un desarrollo organizado, estable y escalable en nuestro proyecto.

## Estructura de ramas

- `main`: Rama principal. Contiene siempre el código de producción estable.
- `develop`: Rama de integración. Aquí se integran las nuevas funcionalidades antes de ser promovidas a `main`.
- `test`: Rama de pre-producción. Aquí se validan cambios importantes antes de pasar a `main`.

### Ramas auxiliares

- `feature/<nombre>`: Para el desarrollo de nuevas características.
- `bugfix/<nombre>`: Para corregir errores encontrados en `develop` o `test`.
- `hotfix/<nombre>`: Para corregir errores críticos directamente en producción (`main`).
- `release/<versión>`: Preparación de una nueva versión estable.

## Flujo de trabajo básico

1. **Crear una nueva funcionalidad**
   - Basarse en `develop`.
   - Crear una rama `feature/nombre-claro`.
   - Hacer commits frecuentes y descriptivos.
   - Hacer *pull request* a `develop` cuando esté terminado.

2. **Corrección de errores**
   - Errores en desarrollo: rama `bugfix/nombre` desde `develop`.
   - Errores críticos en producción: rama `hotfix/nombre` desde `main`.

3. **Preparar una versión para release**
   - Crear rama `release/x.y.z` desde `develop`.
   - Corregir últimos detalles, optimizar y documentar.
   - Merge en `test` para validaciones.
   - Una vez validado, mergear en `main` y `develop`.
   - Taggear la versión en `main`.

4. **Tests**
   - Todo lo que esté en `test` debe ser probado intensivamente.
   - Sólo después de aprobación en `test`, se pasa a `main`.

## Reglas generales

- **Commits**: Descriptivos y en inglés preferentemente.
- **Pull Requests**: No merges directos. Siempre revisión por al menos otro miembro.
- **Branch Naming**: Usar nombres claros y cortos.
- **Merge Policy**: Merge siempre a través de Pull Request, nunca directo a `main`, `develop` o `test`.

## Ejemplo rápido

```bash
# Crear una nueva funcionalidad
git checkout develop
git pull
git checkout -b feature/nueva-funcionalidad

# Trabajar, trabajar...

git add .
git commit -m "Add login functionality"
git push origin feature/nueva-funcionalidad

# Luego hacer Pull Request a develop
