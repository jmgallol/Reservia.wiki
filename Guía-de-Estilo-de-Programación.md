# Guía de estilo de programación

Para mantener un estilo de código consistente en todo el proyecto se utilizarán **ESLint** y **Prettier**.

ESLint será el **linter escogido para el proyecto**, mientras que Prettier será utilizado como herramienta complementaria para realizar el formateo automático del código.

---

## 1. ESLint

ESLint es una herramienta de análisis estático que permite revisar código JavaScript y TypeScript sin necesidad de ejecutarlo.

En el proyecto se utilizará para:

* Detectar errores antes de ejecutar la aplicación.
* Detectar malas prácticas.
* Aplicar reglas de calidad.
* Mantener estándares comunes entre los integrantes del equipo.

Por ejemplo, ESLint puede detectar una variable declarada pero nunca utilizada.

```ts
const title = 'Hola Vue';
const num1 = 8;
```

Si `num1` nunca es utilizado, ESLint deberá reportarlo para que el desarrollador corrija el problema.

---

## 2. Configuración de ESLint

La configuración común de ESLint deberá mantenerse en:

```text
eslint.config.ts
```

Las reglas deberán configurarse de manera centralizada en este archivo para que todos los integrantes del equipo utilicen los mismos criterios de análisis.

---

## 3. ¿Dónde se ejecutará ESLint?

ESLint deberá ejecutarse desde una **terminal ubicada en la carpeta raíz del proyecto Vue**, es decir, en la carpeta `Reservia/`.

Esta es la carpeta donde se encuentra el archivo `package.json` que contiene los scripts utilizados por el proyecto.

Por lo tanto, antes de ejecutar ESLint se debe verificar que la terminal se encuentre dentro de:

```bash
cd Reservia
```

Una vez ubicados en esta carpeta, se ejecutará:

```bash
npm run lint:eslint
```

Por ejemplo:

```text
...\Reservia> npm run lint:eslint
```

El comando analizará el código del proyecto y reportará los problemas encontrados.

Los errores reportados por ESLint deberán revisarse y corregirse antes de integrar los cambios al repositorio.

---

## 4. Prettier

Prettier complementará a ESLint encargándose exclusivamente del **formato del código**.

Prettier no:

* Corrige errores lógicos.
* Compila el proyecto.
* Optimiza el rendimiento.

Su responsabilidad es reescribir el código manteniendo un estilo consistente.

Prettier soporta los tipos de archivos utilizados en el proyecto, incluyendo:

* JavaScript.
* TypeScript.
* HTML.
* CSS.
* JSON.
* Markdown.
* Componentes Vue (`.vue`).

---

## 5. Configuración de Prettier

Siguiendo la configuración utilizada en clase, el archivo `.prettierrc.json` utilizará:

```json
{
  "$schema": "https://json.schemastore.org/prettierrc",
  "semi": true,
  "singleQuote": true,
  "printWidth": 140
}
```

Esto establece, entre otras cosas:

* Uso de punto y coma.
* Uso de comillas simples.
* Un ancho máximo de línea configurado en `140`.

El formato no deberá depender de las preferencias personales de cada integrante, sino de esta configuración común.

---

## 6. ¿Dónde se ejecutará Prettier?

Al igual que ESLint, Prettier deberá ejecutarse desde una **terminal ubicada en la carpeta raíz del proyecto Vue (`Reservia/`)**, donde se encuentra el archivo `package.json`.

Desde esta ubicación se ejecutará:

```bash
npm run format
```

Por ejemplo:

```text
...\Reservia> npm run format
```

Este comando aplicará el formato configurado a los archivos correspondientes del proyecto.

---

## 7. ¿Cuándo se deben ejecutar?

Durante el desarrollo, cada integrante podrá ejecutar estas herramientas cuando necesite verificar o formatear su código.

Sin embargo, **antes de realizar un `push` al repositorio**, se deberán ejecutar obligatoriamente ambos comandos.


se ejecutará primero:

```bash
npm run format
```

y posteriormente:

```bash
npm run lint:eslint
```

El flujo esperado será:

```text
Modificar código
      ↓
Guardar cambios
      ↓
Ubicarse en frontend/
      ↓
npm run format
      ↓
npm run lint:eslint
      ↓
Corregir errores si existen
      ↓
Commit
      ↓
Push
```

De esta manera, el código que se suba al repositorio mantendrá un formato consistente y cumplirá las reglas de calidad definidas para el proyecto.

## 8. Formato y Estilo de Código

Para mantener la consistencia, legibilidad y facilitar la revisión de código dentro del equipo, se deben seguir las siguientes directrices de estilo:

* **Uso de comillas:** Se deben utilizar estrictamente **comillas simples (`' '`)** para definir cadenas de texto. Las comillas dobles (`" "`) quedan reservadas únicamente para casos donde sea necesario evitar el escape de caracteres dentro de la cadena.

* **Orden de importaciones:** Todas las importaciones de módulos, librerías o componentes deben organizarse en **orden alfabético** al inicio de cada archivo. Se recomienda agrupar primero las dependencias externas (de terceros) y luego las importaciones locales del proyecto, ordenando cada bloque alfabéticamente.