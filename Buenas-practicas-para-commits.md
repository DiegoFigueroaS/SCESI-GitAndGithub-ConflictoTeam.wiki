
# Buenas Prácticas para Escribir Mensajes de Commit

El mensaje de commit debe ser **escaneable**, **claro** y **entendible** para cualquier persona que participe en el proyecto, ya sea actual o en el futuro.

A continuación se presentan **6 reglas fundamentales** que deben seguirse.

---

## 1. Usa el verbo en imperativo (Add, Change, Fix, Remove, ...)

- El mensaje debe describir **qué cambia el commit** en forma de orden, no en pasado ni en futuro.
- El verbo debe ser en **presente imperativo**: "add", "fix", "remove", "update".
- Piensa que debe completar esta frase: "**Si aplico este commit, entonces este commit...**"

**Ejemplos correctos:**
- `add search feature`
- `fix problem with login`
- `change color scheme`

❌ Incorrecto: `added search feature` / `fixed login bug`

---

## 2. No uses punto final ni puntos suspensivos

- Los títulos de los commits **no deben terminar en punto (`.`)** ni usar **puntos suspensivos (`...`)**.
- La puntuación es innecesaria en el resumen breve.

**Correcto:**
- `fix typo in README`

❌ Incorrecto:
- `fix typo in README.`
- `fix typo in README...`

---

## 3. Máximo 50 caracteres en el título del commit

- El resumen (el título) debe ser **conciso y directo**.
- Si no puedes explicar el cambio en 50 caracteres, probablemente tu commit debería dividirse en varios.

**Correcto:**
- `add modal for user creation`

❌ Incorrecto:
- `add modal for user creation and also implement login validations`

---

## 4. Añade contexto adicional en el cuerpo del commit

- Si es necesario, añade detalles adicionales tras una línea en blanco.
- El cuerpo del commit puede explicar el **por qué** y **cómo** del cambio.
- Aquí sí se utilizan reglas gramaticales normales (puntos, comas, párrafos).

**Ejemplo:**
```
fix login error when password is missing

this issue happened because the backend was returning 400 without
a clear error message. now we correctly show a validation message
on the client side.
```

---

## 5. Usa prefijos semánticos en los commits

Adopta un estándar de prefijos para identificar rápidamente el tipo de cambio:

| Prefijo  | Descripción                                  |
|:--------|:---------------------------------------------|
| feat    | Nueva funcionalidad                         |
| fix     | Corrección de un bug                         |
| perf    | Mejoras de rendimiento                       |
| build   | Cambios en configuración de build / CI/CD    |
| ci      | Cambios en la integración continua           |
| docs    | Cambios de documentación                     |
| refactor| Refactorización de código sin cambios de funcionalidad |
| style   | Cambios de formato (espacios, comas)          |
| test    | Añadir o actualizar tests                    |

**Formato recomendado:**
```
<tipo>(opcional-scope): descripción corta
```

**Ejemplos:**
- `feat(auth): add password reset feature`
- `fix(api): fix null pointer exception`
- `docs(readme): update installation instructions`

---

## 6. Considera usar herramientas automáticas

- **Husky**: para lanzar validaciones automáticas antes de commits o pushes.
- **Commitlint**: para asegurar que los commits sigan la convención definida.
- **Commitizen**: para facilitar la escritura de commits semánticos de manera asistida.

**Instalación rápida:**

```bash
npm install --save-dev husky @commitlint/{config-conventional,cli}
npx husky install
npm set-script prepare "husky install"
npm run prepare

npx husky add .husky/commit-msg 'npx --no-install commitlint --edit "$1"'
```

---

# Ejemplo Completo

```
feat(ui): add modal button for room booking

this commit adds a new modal button that allows users to book rooms
directly from the room list page. connected the button with the
backend API and added client-side validations for required fields.
```

---

> **Recuerda:** un buen commit no solo facilita el trabajo en equipo, sino también la automatización, la trazabilidad y el despliegue continuo (CI/CD).

---