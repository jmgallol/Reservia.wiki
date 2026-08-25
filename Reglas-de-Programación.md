# Reglas de programación

El objetivo de estas reglas es mantener un código consistente, legible, mantenible y fácil de comprender para todos los integrantes del equipo.

Todos los desarrolladores deberán seguir estas convenciones durante la implementación del proyecto. El código generado mediante herramientas de inteligencia artificial también deberá adaptarse a estas reglas antes de incorporarse al repositorio.

---

# 1. Reglas generales

1. Cada archivo, componente, servicio, store o módulo debe tener una responsabilidad claramente definida.
2. Se debe aplicar el principio de **Single Responsibility Principle (SRP)** siempre que sea posible.
3. Se debe evitar duplicar lógica.
4. La lógica reutilizable debe extraerse al archivo o capa correspondiente.
5. Los nombres de archivos, variables, funciones, componentes y métodos deben describir claramente su propósito.
6. Se debe evitar agregar código, helpers, archivos o abstracciones que no sean necesarios.
7. No se debe dejar código, variables o importaciones sin utilizar.
8. El código debe mantener una estructura consistente entre todos los integrantes del equipo.
9. Antes de incorporar código generado mediante IA, el desarrollador debe entenderlo y adaptarlo a las reglas del proyecto.

---

# 2. TypeScript y tipado

El proyecto utilizará **TypeScript**.

## 2.1. Funciones y métodos

Las funciones y métodos deben definir correctamente los tipos de sus parámetros y retornos.

```ts
function calculateTotal(price: number, tax: number): number {
  return price + tax;
}
```

## 2.2. Dominio de la aplicación

Siempre se deberán tipar los elementos relacionados con el dominio de la aplicación.

Esto incluye:

* Entidades.
* Interfaces.
* DTOs.
* Contratos de datos.
* Respuestas de servicios.
* Parámetros y retornos de servicios.

Las diapositivas del curso establecen que el código relacionado con el dominio y las funciones/métodos debe estar tipado.

## 2.3. Evitar `any`

Se debe evitar el uso de:

```ts
any
```

cuando exista la posibilidad de definir correctamente el tipo.

No recomendado:

```ts
function login(user: any): any {
  // ...
}
```

Recomendado:

```ts
function login(user: UserInterface): void {
  // ...
}
```

## 2.4. Inferencia de TypeScript

No es necesario agregar tipos explícitos cuando TypeScript pueda inferirlos claramente.

```ts
const age = 25;
```

No es necesario escribir:

```ts
const age: number = 25;
```

La inferencia de tipos en variables locales es aceptada cuando el tipo es evidente.

---

# 3. Interfaces y Types

Las estructuras importantes del dominio deberán estar correctamente definidas.

## 3.1. Interfaces

Se utilizará `interface` principalmente para representar objetos y contratos.

Ejemplo:

```ts
export interface RestaurantInterface {
  id: number;
  name: string;
  category: string;
  city: string;
}
```

Las interfaces deberán almacenarse dentro de:

```text
src/interfaces/
```

## 3.2. Types

Se utilizará `type` principalmente para:

* Uniones.
* Literales.
* Tipos derivados.
* Tipos compuestos.

Ejemplo:

```ts
export type UserRole = 'client' | 'admin';
```

También puede mantenerse un `type` relacionado directamente con una interfaz dentro del mismo archivo cuando el equipo así lo defina.

Ejemplo:

```ts
export type UserRole = 'client' | 'admin';

export interface UserInterface {
  id: number;
  name: string;
  role: UserRole;
}
```

## 3.3. Importaciones de tipos

Cuando una importación únicamente se utilice como tipo, deberá utilizarse:

```ts
import type { UserInterface } from '@/interfaces/UserInterface';
```

La distinción entre `interface` para contratos y `type` para construcciones más flexibles también es trabajada explícitamente en las diapositivas.

---

# 4. Organización de importaciones

Las importaciones deberán mantenerse en **orden alfabético**.

Ejemplo:

```ts
import AboutView from '@/views/AboutView.vue';
import AdminDashboardView from '@/views/AdminDashboardView.vue';
import AuthView from '@/views/AuthView.vue';
import HomeView from '@/views/HomeView.vue';
```

La regla de importaciones en orden alfabético fue señalada expresamente durante las revisiones de código del curso.

Cuando existan grupos diferentes de importaciones podrán separarse mediante espacios para mejorar la lectura.

Ejemplo:

```ts
import { computed, ref } from 'vue';

import { defineStore } from 'pinia';

import type { UserInterface } from '@/interfaces/UserInterface';

import { AuthService } from '@/services/AuthService';
```

---

# 5. Organización interna del código

Los archivos deberán organizarse mediante comentarios que permitan identificar rápidamente las diferentes secciones del código.

No es obligatorio utilizar todas las secciones. Solo deberán incluirse aquellas que realmente existan dentro del archivo.

En un `<script>` se seguirá, cuando corresponda, una estructura similar a:

```ts
// Imports

// Props

// Emits

// Variables

// Variables reactivas

// Computed

// Selectores

// Watchers

// Métodos

// Lifecycle
```

Ejemplo:

```vue
<script setup lang="ts">
// Imports
import { computed, ref } from 'vue';

// Variables
const title = 'Reservas';

// Variables reactivas
const selectedStatus = ref('all');

// Computed
const filteredReservations = computed(() => {
  // ...
});

// Métodos
function handleReservation(): void {
  // ...
}
</script>
```

El objetivo de estos comentarios es **separar visualmente las responsabilidades del archivo y facilitar su lectura**.

No se deben agregar comentarios innecesarios que simplemente repitan lo que hace una línea de código.

---

# 6. Organización del Template

Los templates que contengan varias secciones podrán organizarse mediante comentarios.

Ejemplo:

```vue
<template>
  <!-- Header -->
  <header>
    ...
  </header>

  <!-- Filtros -->
  <section>
    ...
  </section>

  <!-- Tabla de reservas -->
  <section>
    ...
  </section>

  <!-- Modal -->
  <BaseModal>
    ...
  </BaseModal>
</template>
```

Los comentarios deben representar bloques funcionales importantes y no cada elemento individual.

No recomendado:

```vue
<!-- Botón -->
<button>Guardar</button>

<!-- Texto -->
<p>Reserva creada</p>
```

Recomendado:

```vue
<!-- Acciones de reserva -->
<div>
  <button>Confirmar</button>
  <button>Cancelar</button>
</div>
```

---

# 7. Componentes Vue

Todos los componentes deberán desarrollarse como **Single File Components (SFC)** utilizando archivos `.vue`.

Las diapositivas definen un SFC como un archivo que reúne lógica, template y estilos.

La estructura utilizada será:

```vue
<script setup lang="ts">
// Lógica
</script>

<template>
  <!-- Interfaz -->
</template>

<style>
/* Estilos adicionales cuando sean necesarios */
</style>
```

## Reglas

1. Se utilizará **Composition API**.
2. Se utilizará:

```vue
<script setup lang="ts">
```

3. Cada componente deberá tener una responsabilidad clara.
4. Los componentes reutilizables deberán recibir información mediante `props` cuando corresponda.
5. Los componentes deberán comunicar acciones mediante eventos cuando corresponda.
6. Las `props` y los eventos deberán estar correctamente tipados.
7. Un componente no deberá contener lógica de negocio que corresponda a un Service.
8. Los componentes **no deberán acceder directamente a los Stores**.
9. Si un componente necesita ejecutar una operación relacionada con el estado de la aplicación, deberá utilizar el Service correspondiente.

---

# 8. Vistas

Las vistas representan las diferentes páginas de la aplicación.

Se almacenarán dentro de:

```text
src/views/
```

## Reglas

1. Toda vista debe desarrollarse mediante un archivo `.vue`.
2. Las vistas deberán utilizar Single File Components.
3. Las vistas deberán utilizar `<script setup lang="ts">`.
4. Los nombres deberán utilizar **PascalCase**.
5. Las vistas deberán terminar con el sufijo `View`.

Ejemplos:

```text
HomeView.vue
AuthView.vue
RestaurantsView.vue
AdminDashboardView.vue
```

6. Las vistas deben encargarse principalmente de construir y coordinar la interfaz de una página.
7. No deben contener lógica de negocio que pueda reutilizarse.
8. No deben realizar directamente operaciones CRUD.
9. No deben acceder directamente a los Stores.
10. Para obtener o modificar información deberán utilizar el Service correspondiente.

---

# 9. Comunicación entre capas

Por convención del equipo, se establece el siguiente flujo:

```text
Vista / Componente
        ↓
      Service
        ↓
       Store
```

## Reglas

1. Solamente los **Services** podrán comunicarse directamente con los **Stores**.
2. Las vistas no deberán importar directamente Stores.
3. Los componentes no deberán importar directamente Stores.
4. Las operaciones relacionadas con datos deberán solicitarse mediante el Service correspondiente.
5. Los Services serán responsables de interactuar con los Stores y modificar o consultar su estado cuando corresponda.
6. Esta regla debe mantenerse de forma consistente en todo el proyecto.

No recomendado:

```ts
import { useReservationStore } from '@/stores/reservations';

const reservationStore = useReservationStore();

reservationStore.cancelReservation(id);
```

directamente desde una vista.

Recomendado:

```ts
import { ReservationService } from '@/services/ReservationService';

ReservationService.cancelReservation(id);
```

Y dentro del Service:

```ts
import { useReservationStore } from '@/stores/reservations';

export class ReservationService {
  static cancelReservation(id: number): void {
    const reservationStore = useReservationStore();

    reservationStore.cancelReservation(id);
  }
}
```

Esta convención del equipo complementa el objetivo de la capa de servicios visto en clase: separar la lógica de la UI, reducir acoplamiento, centralizar reglas y ocultar la fuente de datos a los componentes.

---

# 10. Services

Los Services deberán almacenarse dentro de:

```text
src/services/
```

Ejemplos:

```text
AuthService.ts
RestaurantService.ts
ReservationService.ts
ReviewService.ts
```

La capa de servicios permite separar la lógica de negocio de la interfaz, reducir acoplamiento, reutilizar lógica y facilitar cambios de infraestructura.

## Reglas

1. Los Services contienen las funciones relacionadas con las operaciones del dominio.
2. Las operaciones CRUD deberán implementarse dentro de los Services.
3. Las vistas y componentes deberán utilizar los Services para realizar estas operaciones.
4. Los Services podrán comunicarse con los Stores.
5. Las funciones de los Services deberán definir los tipos de sus parámetros y retornos.
6. Los Services no deberán contener código visual.
7. Cada Service deberá encargarse únicamente del dominio correspondiente.

---

# 11. CRUD en Services

Las operaciones CRUD deberán estar centralizadas dentro del Service de cada entidad.

CRUD representa:

```text
Create
Read
Update
Delete
```

Por ejemplo:

```text
RestaurantService
├── getRestaurants()
├── getRestaurantById()
├── createRestaurant()
├── updateRestaurant()
└── deleteRestaurant()
```

Ejemplo:

```ts
export class RestaurantService {
  static getRestaurants(): RestaurantInterface[] {
    // ...
  }

  static getRestaurantById(id: number): RestaurantInterface | undefined {
    // ...
  }

  static createRestaurant(restaurant: RestaurantInterface): void {
    // ...
  }

  static updateRestaurant(restaurant: RestaurantInterface): void {
    // ...
  }

  static deleteRestaurant(id: number): void {
    // ...
  }
}
```

Las operaciones adicionales relacionadas con el dominio también deberán mantenerse en el Service correspondiente.

Por ejemplo:

```text
ReservationService
├── createReservation()
├── updateReservation()
├── cancelReservation()
├── confirmReservation()
└── completeReservation()
```

---

# 12. Stores — Pinia

Los Stores deberán utilizar **Pinia**, la librería oficial de manejo de estado utilizada en el proyecto.

Los stores deberán almacenarse dentro de:

```text
src/stores/
```

Ejemplos:

```text
auth.ts
restaurants.ts
reservations.ts
reviews.ts
```

## Reglas

1. Se utilizarán **Setup Stores**.
2. Cada Store deberá definirse utilizando `defineStore`.
3. Cada Store deberá tener un identificador claro.
4. Las variables definidas con `ref` representarán el estado del Store.
5. Los valores derivados podrán utilizar `computed`.
6. Los Stores deberán representar estado compartido o global.
7. No se debe utilizar un Store para información que solamente pertenece a un componente.
8. Los componentes y vistas no deberán acceder directamente a los Stores.
9. Los Services serán la capa encargada de interactuar con ellos.
10. Se debe evitar duplicar el mismo estado en diferentes Stores.

Las diapositivas establecen específicamente el uso de `defineStore`, Setup Stores y `ref` para representar el state.

---

# 13. Vue Router

La navegación de la aplicación deberá manejarse mediante **Vue Router**.

La configuración principal deberá mantenerse dentro de:

```text
src/router/
```

Vue Router permite rutas con nombre, parámetros dinámicos, route guards, metadatos y navegación SPA.

## Reglas

1. Toda ruta debe estar asociada a una vista.
2. Las rutas deben tener nombres claros.
3. Los `path` deberán describir claramente el recurso o página.
4. Se utilizarán rutas dinámicas cuando sea necesario identificar un recurso.

Ejemplo:

```text
/restaurants/:id
```

5. Los permisos y requerimientos de autenticación podrán representarse mediante `meta`.
6. Los navigation guards deberán encargarse únicamente de navegación y permisos.
7. No se deberá implementar lógica de restaurantes, reservas o reseñas dentro del Router.
8. Las rutas internas deberán navegar mediante Vue Router.

Por ejemplo:

```vue
<RouterLink :to="{ name: 'restaurants' }">
  Restaurantes
</RouterLink>
```

No se deberá utilizar:

```html
<a href="/restaurants">
  Restaurantes
</a>
```

para navegación interna de la SPA, ya que `RouterLink` evita la recarga completa de la página.

## Comunicación del Router con estado

Debido a la regla del equipo que establece que solamente los Services se comunican con los Stores, los navigation guards que necesiten conocer autenticación o rol deberán consultar esa información mediante el Service correspondiente.

Flujo:

```text
Vue Router
    ↓
AuthService
    ↓
AuthStore
```

En lugar de:

```text
Vue Router
    ↓
AuthStore
```

Esto mantiene consistente la arquitectura definida por el equipo.

---

# 14. Utils

Las funciones generales que no pertenezcan directamente a la lógica de negocio deberán almacenarse dentro de:

```text
src/utils/
```

Ejemplos:

```text
src/utils/
├── formatCurrency.ts
├── formatDate.ts
└── formatTime.ts
```

## Reglas

1. Los `utils` deben ser funciones pequeñas y reutilizables.
2. No deberán contener estado global.
3. No deberán contener lógica de negocio.
4. No deberán realizar operaciones CRUD.
5. No deberán acceder a Stores.
6. No deberán depender de una vista específica.

Ejemplo:

```ts
export function formatCurrency(value: number): string {
  return `$${value.toLocaleString()}`;
}
```

---

# 15. Funciones de formateo

Las funciones cuya responsabilidad sea únicamente transformar la presentación de un dato deberán almacenarse en `utils/`.

Ejemplos:

```ts
formatCurrency()
formatDate()
formatTime()
formatRating()
```

No se deberán colocar estas funciones directamente en múltiples componentes.

No recomendado:

```ts
function formatDate(...) {
  // repetido en varias vistas
}
```

Recomendado:

```ts
import { formatDate } from '@/utils/formatDate';
```

**Nota:** estas funciones de formateo no deben confundirse con **Prettier**, que es el formateador automático de código utilizado por el proyecto.

---

# 16. Reactividad

Se deberá utilizar `ref` cuando un valor necesite ser reactivo.

Ejemplo:

```ts
const selectedStatus = ref('pending');
```

Para acceder o modificar el valor desde TypeScript:

```ts
selectedStatus.value = 'confirmed';
```

No es necesario utilizar `ref` cuando un valor no cambia.

Ejemplo:

```ts
const title = 'Reservas';
```

---

# 17. Props y Emits

Los componentes reutilizables deberán recibir información mediante `props` cuando corresponda.

Las Props deberán estar tipadas.

Ejemplo:

```ts
interface Props {
  rating: number;
  readonly?: boolean;
}

const props = defineProps<Props>();
```

Cuando un componente necesite informar una acción al componente padre deberá utilizar eventos.

Ejemplo:

```ts
const emit = defineEmits<{
  change: [rating: number];
}>();
```

Los componentes no deberán modificar directamente información que sea responsabilidad de otra capa.

---

# 18. Estilos

Se utilizará principalmente **Tailwind CSS** para construir la interfaz.

Tailwind utiliza un enfoque `utility-first`, donde cada clase representa una responsabilidad visual específica.

## Reglas

1. Se utilizarán utilidades de Tailwind siempre que sea posible.
2. Se evitará crear CSS adicional cuando Tailwind ya permita implementar fácilmente el estilo.
3. El CSS personalizado se utilizará cuando sea realmente necesario.
4. Los estilos no deberán contener lógica de negocio.

---

# 19. Estructura general del proyecto

La estructura esperada será similar a:

```text
src/
├── assets/
├── components/
├── dtos/
├── interfaces/
├── router/
├── services/
├── stores/
├── utils/
├── views/
├── App.vue
└── main.ts
```

Cada carpeta deberá mantener una responsabilidad clara:

```text
components/  → Componentes reutilizables de interfaz
dtos/        → Contratos para operaciones específicas
interfaces/  → Contratos del dominio
router/      → Rutas y navegación
services/    → Lógica y operaciones CRUD
stores/      → Estado global
utils/       → Funciones generales y formateadores
views/       → Páginas de la aplicación
```

---

# 20. Flujo general de la aplicación

La arquitectura definida por el equipo deberá mantener, en general, el siguiente flujo:

```text
Vista / Componente
        ↓
      Service
        ↓
       Store
```

Cuando exista comunicación HTTP:

```text
Vista / Componente
        ↓
      Service
        ↓
       Store
        ↓
 Servicio HTTP / Axios
        ↓
        API
```

Las responsabilidades no deberán mezclarse entre capas.

---

# 21. Código generado mediante IA

Las herramientas de inteligencia artificial pueden utilizarse como apoyo durante el desarrollo.

Sin embargo:

1. El desarrollador debe comprender el código antes de incorporarlo.
2. El código generado deberá respetar estas reglas.
3. La IA no deberá decidir arbitrariamente la arquitectura del proyecto.
4. No se deberán crear capas, archivos o abstracciones innecesarias.
5. Si el código generado utiliza `any`, rompe la separación de responsabilidades o accede directamente a Stores desde vistas/componentes, deberá corregirse antes de integrarse.
6. Todo código generado mediante IA deberá pasar las mismas revisiones que el código escrito manualmente.

El curso establece expresamente que el código autogenerado debe acomodarse a los estándares definidos por el equipo y las clases.

---

# 22. Antes de integrar código

Antes de realizar un push, cada integrante deberá verificar que:

* El código compila correctamente.
* No existen errores conocidos de ESLint.
* El código fue formateado con Prettier.
* No existen variables o importaciones sin utilizar.
* No se utilizó `any` innecesariamente.
* Las funciones y métodos importantes están correctamente tipados.
* Las importaciones están organizadas alfabéticamente.
* Las vistas y componentes no acceden directamente a Stores.
* Los CRUD están implementados mediante Services.
* Los Services son la capa que interactúa con Stores.
* Los formatters reutilizables están dentro de `utils/`.
* Los archivos mantienen las secciones organizadas mediante comentarios cuando corresponda.
* Las vistas están correctamente asociadas con sus rutas.
* Los componentes utilizan SFC y TypeScript.
* El código respeta las responsabilidades de cada capa.

---

# Regla final

El objetivo no es únicamente que el código funcione.

El código debe funcionar **manteniendo la arquitectura, responsabilidades, tipado y convenciones definidas por el equipo**.

Si un cambio no cumple estas reglas, deberá ajustarse antes de ser integrado al proyecto.
