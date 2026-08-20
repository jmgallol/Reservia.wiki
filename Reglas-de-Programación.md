# Reglas de programación

El objetivo de estas reglas es mantener una estructura de desarrollo consistente, mantenible y fácil de comprender para todos los integrantes del equipo.

Las reglas deberán ser respetadas por cualquier código que se incorpore al proyecto, incluyendo código generado con herramientas de inteligencia artificial.

---

## 1. TypeScript y tipado

### 1.1. Funciones y métodos

Las funciones y métodos relacionados con la lógica de la aplicación deben definir los tipos de sus parámetros y retornos.

```ts
function calculateTotal(price: number, tax: number): number {
  return price + tax;
}
```

### 1.2. Dominio de la aplicación

Siempre se deben tipar los elementos relacionados con el dominio de la aplicación, incluyendo:

* Modelos.
* Entidades.
* DTOs.
* Contratos de API.
* Interfaces.

Por ejemplo:

```ts
export interface BookInterface {
  id: number;
  title: string;
  category: string;
  price: number;
  stock: number;
}
```

### 1.3. Evitar `any`

Se debe evitar el uso de `any` cuando sea posible definir correctamente el tipo de la información.

### 1.4. Inferencia de tipos

No es necesario declarar explícitamente el tipo de variables locales cuando TypeScript pueda inferirlo claramente.

```ts
const age = 25;
```

---

## 2. Interfaces y tipos

Se utilizará `interface` principalmente para representar objetos y contratos.

```ts
export interface BookInterface {
  id: number;
  title: string;
  category: string;
}
```

Se utilizará `type` para construir tipos más flexibles o compuestos.

```ts
export type CreateBookDTO = Omit<BookInterface, 'id'>;
```

Las interfaces deberán almacenarse en:

```text
src/interfaces/
```

Los DTOs deberán almacenarse en:

```text
src/dtos/
```

---

## 3. Rutas

La navegación de la aplicación deberá manejarse mediante **Vue Router**.

Las rutas deberán definirse dentro de:

```text
src/router/
```

### Reglas

1. Toda ruta debe estar asociada a una vista.
2. Las rutas deben representar claramente la página a la cual permiten acceder.
3. Se utilizarán parámetros dinámicos cuando sea necesario identificar un recurso específico.

Ejemplo:

```text
/books/:id
```

4. La lógica de negocio no deberá escribirse directamente dentro de la definición de las rutas.
5. Cuando corresponda podrán utilizarse las funcionalidades de Vue Router vistas en clase, como:

   * Rutas con nombre.
   * Rutas anidadas.
   * Parámetros dinámicos.
   * Route guards.
   * Metadatos.
   * Lazy loading.

---

## 4. Vistas

Las vistas representan las diferentes páginas de la aplicación y deberán almacenarse en:

```text
src/views/
```

### Reglas

1. Toda vista deberá desarrollarse como un **Single File Component (SFC)** utilizando archivos `.vue`.
2. Las vistas deberán utilizar TypeScript.
3. Una vista deberá enfocarse principalmente en la presentación e interacción con el usuario.
4. La lógica de negocio reutilizable no deberá implementarse directamente en la vista.
5. Cuando exista una capa de servicios, las vistas deberán utilizarla para acceder a la lógica correspondiente.

Ejemplos:

```text
HomeView.vue
AboutView.vue
BooksIndexView.vue
BooksShowView.vue
BooksCreateView.vue
```

---

## 5. Componentes

Vue utiliza una arquitectura basada en componentes.

Los componentes deberán desarrollarse utilizando **Single File Components (`.vue`)**.

La estructura utilizada será:

```vue
<script setup lang="ts">
  // Lógica del componente
</script>

<template>
  <!-- Interfaz -->
</template>

<style>
  /* Estilos cuando sean necesarios */
</style>
```

### Reglas

1. Cada componente deberá tener una responsabilidad claramente definida.
2. Se utilizará `<script setup lang="ts">`.
3. La lógica reutilizable o de negocio deberá delegarse a la capa correspondiente.
4. Se utilizará `ref` cuando un dato necesite ser reactivo.

Ejemplo:

```ts
const count = ref(0);
```

Para modificarlo desde TypeScript:

```ts
count.value++;
```

---

## 6. Servicios

La lógica de negocio deberá separarse de las vistas mediante una **capa de servicios**.

Los servicios deberán almacenarse en:

```text
src/services/
```

Ejemplo:

```text
BookService.ts
```

### Reglas

1. Las vistas no deberán conocer directamente cómo se almacenan u obtienen los datos cuando exista un servicio encargado de esta responsabilidad.
2. Las operaciones de búsqueda, creación, modificación o transformación de datos deberán delegarse a los servicios correspondientes.
3. Los métodos de los servicios deberán tener sus parámetros y retornos correctamente tipados.
4. La lógica reutilizable deberá mantenerse fuera de los componentes y vistas.
5. Se deberá evitar duplicar lógica entre diferentes vistas.

Ejemplo:

```ts
export class BookService {
  static getBooks(): BookInterface[] {
    // ...
  }

  static getBookById(id: number): BookInterface | undefined {
    // ...
  }

  static createBook(book: CreateBookDTO): void {
    // ...
  }
}
```

En una vista se deberá preferir:

```ts
const book = BookService.getBookById(id);
```

en lugar de implementar directamente allí la lógica para buscar el libro.

---

## 7. Estado compartido

Para manejar información compartida entre diferentes partes de la aplicación se utilizará **Pinia**.

Los stores deberán almacenarse en:

```text
src/stores/
```

### Reglas

1. Pinia deberá utilizarse únicamente cuando la información necesite ser compartida entre diferentes componentes o vistas.
2. El estado que únicamente pertenece a un componente deberá mantenerse local.
3. Los stores deberán utilizar `defineStore`.
4. El estado reactivo deberá manejarse mediante `ref`.
5. Se deberá evitar duplicar el mismo estado en diferentes partes de la aplicación.

---

## 8. Responsabilidad del código

Cada archivo, componente, servicio o módulo debe tener una responsabilidad claramente definida.

Se deberá buscar aplicar el principio de **Single Responsibility Principle (SRP)**.

Por ejemplo:

* Las rutas se encargan de la navegación.
* Las vistas se encargan de representar páginas.
* Los componentes representan partes reutilizables de la interfaz.
* Los servicios contienen lógica reutilizable o de negocio.
* Los stores manejan estado compartido.
* Las interfaces y DTOs representan contratos de datos.

---

## 9. Código generado mediante IA

Las herramientas de inteligencia artificial pueden utilizarse como apoyo durante el desarrollo.

Sin embargo:

1. El desarrollador debe comprender el código incorporado al proyecto.
2. El código generado deberá adaptarse a las reglas definidas por el equipo.
3. No se deberá incorporar código generado automáticamente que contradiga la arquitectura y los estándares establecidos en el proyecto.

El objetivo no es únicamente que la aplicación funcione, sino que mantenga los patrones definidos por el equipo.
