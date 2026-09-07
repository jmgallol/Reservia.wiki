## REGLAS DE PROGRAMACIÓN

Estas reglas son obligatorias para cualquier código creado, modificado o refactorizado.

Antes de crear código nuevo, revisar los archivos existentes relacionados y mantener las mismas convenciones de estructura, nombres, tipado y organización.

## 1. PRINCIPIOS GENERALES

* Cada archivo debe tener una única responsabilidad.
* Aplicar el principio de responsabilidad única (SRP).
* No mezclar responsabilidades entre capas.
* Evitar lógica duplicada.
* Reutilizar código existente antes de crear código nuevo.
* No crear archivos, clases, Services, Stores, Utils, DTOs o Interfaces innecesarios.
* No dejar código muerto.
* No dejar variables sin utilizar.
* No dejar imports sin utilizar.
* Evitar `any`.
* Mantener nombres claros, específicos y descriptivos.
* Priorizar código simple, legible y mantenible.
* Todos los archivos del mismo tipo deben mantener una estructura similar.
* No modificar archivos que no estén relacionados con la tarea actual.

## 2. SEPARACIÓN DE RESPONSABILIDADES

Mantener las siguientes responsabilidades:

```text
components/
Archivos reutilizables.

views/
Pantallas completas.

services/
Operaciones, CRUD y lógica del dominio.

stores/
Estado global o compartido.

utils/
Lógica técnica reutilizable y sin estado.

dtos/
Datos requeridos por una operación específica.

interfaces/
Contratos y estructuras del dominio.

router/
Navegación, rutas y permisos.
```

No colocar lógica en una capa que corresponda a otra.

## 3. COMUNICACIÓN ENTRE CAPAS

El flujo principal debe ser:

```text
View / Component
    |
    v
Service
    |
    v
Store
```

Solo los Services pueden acceder directamente a los Stores.

No permitido:

```text
View -> Store
Component -> Store
Router -> Store
```

Permitido:

```text
View -> Service -> Store
Component -> Service -> Store
Router -> AuthService -> AuthStore
```

Views y Components deben utilizar Services para consultar o modificar datos del dominio o estado global.

## 4. TIPADO

* Evitar `any`.
* Tipar elementos relacionados con el dominio.
* Tipar parámetros de funciones.
* Tipar retornos de funciones importantes.
* Tipar Props.
* Tipar Emits.
* Tipar DTOs.
* Tipar Services.
* Tipar estructuras de datos.
* Utilizar la inferencia cuando el tipo sea evidente.
* No agregar tipos redundantes sin necesidad.
* Utilizar tipos específicos cuando exista un conjunto limitado de valores.

Ejemplo:

```ts
type UserRole = 'client' | 'admin';
```

Preferir:

```ts
function selectRating(rating: Rating): void {
  ...
}
```

Evitar:

```ts
function selectRating(rating: any): any {
  ...
}
```

## 5. INTERFACES

* Guardar las Interfaces en `src/interfaces/`.
* Utilizar `interface` para objetos, contratos y entidades.
* Utilizar nombres descriptivos.
* Reutilizar Interfaces existentes antes de crear nuevas.
* No duplicar Interfaces que representen el mismo concepto.

Ejemplo:

```ts
export interface UserInterface {
  id: number;
  name: string;
  role: UserRole;
}
```

Nombres esperados:

```text
UserInterface
RestaurantInterface
ReservationInterface
ReviewInterface
```

## 6. TYPES

Utilizar `type` principalmente para:

* Uniones.
* Literales.
* Estados.
* Roles.
* Valores limitados.
* Tipos derivados.

Ejemplo:

```ts
export type Rating = 1 | 2 | 3 | 4 | 5;

export type ReservationStatus =
  | 'pending'
  | 'confirmed'
  | 'completed'
  | 'cancelled';
```

Si un `type` pertenece directamente a una Interface, puede mantenerse en el mismo archivo.

## 7. IMPORT TYPE

Cuando una importación solamente sea utilizada como tipo, utilizar `import type`.

Correcto:

```ts
import type { Rating } from '@/interfaces/ReviewInterface';
```

Evitar importar tipos como valores normales cuando no sea necesario.

## 8. DTOs

* Guardar los DTOs en `src/dtos/`.
* Utilizar DTOs cuando una operación necesite varios datos relacionados.
* Un DTO debe contener únicamente los datos necesarios para esa operación.
* Reutilizar DTOs existentes.
* Evitar funciones con demasiados parámetros individuales cuando pueden agruparse mediante un DTO.

Preferir:

```ts
create(dto: CreateReservationDTO)
```

En lugar de:

```ts
create(
  clientId,
  restaurantId,
  date,
  time,
  people,
  request,
)
```

Ejemplos:

```text
LoginDTO
CreateReviewDTO
CreateReservationDTO
UpdateRestaurantDTO
```

## 9. IMPORTACIONES

* Mantener los imports organizados.
* Separar imports externos e internos.
* Mantener cada grupo de imports en orden alfabético.
* Separar los grupos mediante una línea en blanco.
* Eliminar imports no utilizados.
* Utilizar `import type` cuando corresponda.
* Mantener el mismo estilo de importaciones entre archivos similares.

Ejemplo:

```ts
import { defineStore } from 'pinia';
import { computed, ref } from 'vue';

import type { UserInterface } from '@/interfaces/UserInterface';
import { AuthService } from '@/services/AuthService';
```

## 10. ORGANIZACIÓN INTERNA DE ARCHIVOS VUE

Mantener siempre el mismo orden cuando las secciones existan:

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

No crear secciones vacías.

Ejemplo:

```vue
<script setup lang="ts">
// Imports
import { computed, ref } from 'vue';

import type { Rating } from '@/interfaces/ReviewInterface';

// Props
interface Props {
  rating: Rating;
}

// Emits
const emit = defineEmits<{
  change: [rating: Rating];
}>();

// Variables
const maxStars = 5;

// Variables reactivas
const selectedRating = ref<Rating>(1);

// Computed
const isMaximumRating = computed(() => {
  return selectedRating.value === maxStars;
});

// Métodos
function selectRating(rating: Rating): void {
  emit('change', rating);
}
</script>
```

## 11. ORGANIZACIÓN DEL TEMPLATE

En Templates grandes utilizar comentarios para separar bloques importantes.

Ejemplo:

```html
<!-- Header -->

<!-- Filtros -->

<!-- Contenido -->

<!-- Acciones -->

<!-- Modal -->
```

No comentar elementos individuales obvios.

Evitar:

```html
<!-- Botón -->
<button>Guardar</button>
```

Los comentarios deben utilizarse únicamente para organizar secciones importantes.

## 12. LEGIBILIDAD

* Dejar espacio entre bloques diferentes.
* El código debe tener espacio para respirar.
* Evitar bloques excesivamente compactos.
* Evitar realizar demasiadas operaciones en una misma línea.
* No crear comentarios que simplemente expliquen código evidente.
* Mantener estructura visual consistente.
* Mantener funciones pequeñas y enfocadas en una responsabilidad.
* Evitar condiciones innecesariamente complejas.
* Preferir nombres descriptivos frente a comentarios que expliquen nombres deficientes.

## 13. VARIABLES NO REACTIVAS

Utilizar una variable normal cuando el valor:

* No necesita actualizar la interfaz.
* No necesita ser observado.
* No cambia.
* Es utilizado únicamente para lógica interna.

Ejemplo:

```ts
const maxStars = 5;
```

No utilizar `ref` innecesariamente.

Evitar:

```ts
const maxStars = ref(5);
```

si el valor nunca cambia.

## 14. REF

Utilizar `ref` cuando:

* El valor puede cambiar.
* El cambio afecta la interfaz.
* Vue necesita observar el valor.

Ejemplo:

```ts
const selectedRating = ref<Rating>(1);
```

En código TypeScript:

```ts
selectedRating.value = 5;
```

No convertir todas las variables automáticamente en `ref`.

## 15. COMPUTED

Utilizar `computed` únicamente para valores derivados de otras variables reactivas.

`computed` debe:

* Depender de variables reactivas.
* Calcular un valor.
* Retornar un valor.
* No producir efectos secundarios.

Regla:

```text
COMPUTED = CALCULAR + RETORNAR
```

Ejemplo:

```ts
const fullName = computed(() => {
  return `${firstName.value} ${lastName.value}`;
});
```

No utilizar `computed` para:

* Llamadas a API.
* Guardar datos en `localStorage`.
* Modificar otras variables reactivas.
* Crear registros.
* Actualizar registros.
* Eliminar registros.
* Redireccionar.
* Ejecutar acciones con efectos secundarios.

## 16. WATCH

Utilizar `watch` cuando se necesite ejecutar una acción debido al cambio de una variable reactiva.

Casos apropiados:

* Realizar una llamada a API debido a un cambio.
* Guardar información en `localStorage`.
* Ejecutar validaciones.
* Ejecutar redirecciones.
* Ejecutar lógica cuando cambia un valor.

Regla:

```text
computed -> calcular un valor.
watch -> ejecutar una acción debido a un cambio.
```

No utilizar `watch` si únicamente se necesita calcular información derivada.

## 17. ELECCIÓN DE VARIABLE

Aplicar siempre esta regla:

```text
No cambia o no afecta la UI
-> variable normal.

Cambia y afecta la UI
-> ref.

Se calcula utilizando variables reactivas
-> computed.

Ejecuta una acción debido a un cambio
-> watch.
```

## 18. COMPONENTS

* Guardar Components en `src/components/`.
* Cada Component debe tener una responsabilidad específica.
* Debe ser reutilizable cuando corresponda.
* Debe recibir información mediante Props.
* Debe comunicar acciones mediante Emits.
* Props y Emits deben estar tipados.
* No acceder directamente a Stores.
* No realizar CRUD directamente.
* No contener lógica de negocio que corresponda a Services.
* No contener lógica técnica reutilizable que corresponda a Utils.
* No modificar directamente estado perteneciente al Parent.

Ejemplos:

```text
StarRating.vue
StatusBadge.vue
BaseModal.vue
```

## 19. VIEWS

* Guardar Views en `src/views/`.
* Una View representa una pantalla completa.
* Utilizar PascalCase.
* Terminar el nombre en `View`.

Ejemplos:

```text
HomeView.vue
RestaurantsView.vue
AdminDashboardView.vue
```

Una View puede:

* Organizar Components.
* Manejar estado local de la pantalla.
* Pasar Props.
* Escuchar Emits.
* Invocar Services.

Una View no debe:

* Acceder directamente a Stores.
* Implementar CRUD.
* Contener lógica de negocio.
* Duplicar lógica existente.
* Contener funciones técnicas reutilizables que correspondan a Utils.

## 20. PROPS

Utilizar Props para enviar información desde Parent hacia Child.

Reglas:

* Tipar todas las Props.
* No modificar Props directamente.
* Recibir únicamente los datos necesarios.
* Utilizar una Interface o DTO cuando corresponda enviar una estructura completa.

Ejemplo:

```ts
interface Props {
  rating: Rating;
  readonly?: boolean;
}

const props = defineProps<Props>();
```

Flujo:

```text
Parent
  |
  v
Props
  |
  v
Child
```

## 21. EMITS

Utilizar Emits para comunicar acciones desde Child hacia Parent.

Reglas:

* Tipar todos los Emits.
* El Child informa qué ocurrió.
* El Parent decide qué hacer.
* El Child no modifica directamente estado externo.

Ejemplo:

```ts
const emit = defineEmits<{
  change: [rating: Rating];
}>();
```

Emitir:

```ts
emit('change', rating);
```

Parent:

```vue
<StarRating
  :rating="selectedRating"
  @change="handleRatingChange"
/>
```

Flujo completo:

```text
Parent
  |
  v
Props
  |
  v
Child
  |
  v
Emit
  |
  v
Parent
```

## 22. SERVICES

* Guardar Services en `src/services/`.
* Los Services contienen CRUD y operaciones del dominio.
* Solo los Services pueden acceder directamente a Stores.
* Tipar parámetros y retornos.
* Utilizar DTOs cuando corresponda.
* No contener código visual.
* No contener Components.
* No duplicar lógica.
* Mantener cada Service enfocado en su dominio.

Ejemplos:

```text
AuthService
RestaurantService
ReservationService
ReviewService
```

## 23. NOMBRES DE MÉTODOS EN SERVICES

Regla obligatoria:

Los métodos de un Service no deben repetir el nombre del dominio, entidad o clase a la que ya pertenece el Service.

El nombre del Service ya proporciona el contexto.

Si existe:

```text
RestaurantService
```

No utilizar:

```ts
getRestaurants()
getRestaurant()
getRestaurantById()
createRestaurant()
updateRestaurant()
deleteRestaurant()
changeRestaurantStatus()
```

Utilizar:

```ts
getAll()
getById()
create()
update()
delete()
changeStatus()
```

Ejemplo:

```ts
class RestaurantService {
  getAll()
  getById(id)
  create(dto)
  update(id, dto)
  delete(id)
  changeStatus(id, status)
}
```

No utilizar:

```ts
class RestaurantService {
  getRestaurants()
  getRestaurantById(id)
  createRestaurant(dto)
  updateRestaurant(id, dto)
}
```

La misma regla aplica para todos los Services.

### ReservationService

Correcto:

```ts
getAll()
getById()
create()
update()
cancel()
confirm()
complete()
```

Incorrecto:

```ts
getReservations()
getReservationById()
createReservation()
updateReservation()
cancelReservation()
confirmReservation()
```

### ReviewService

Correcto:

```ts
getAll()
getById()
create()
update()
delete()
```

Incorrecto:

```ts
getReviews()
getReviewById()
createReview()
updateReview()
deleteReview()
```

### AuthService

Correcto:

```ts
login()
logout()
getCurrentUser()
isAuthenticated()
```

No agregar palabras redundantes cuando el contexto ya es claro.

Los nombres deben expresar la acción, no repetir el nombre de la clase.

## 24. CRUD EN SERVICES

Para operaciones CRUD utilizar preferiblemente nombres consistentes:

```ts
getAll()
getById()
create()
update()
delete()
```

Agregar nombres específicos únicamente cuando la operación sea diferente al CRUD básico.

### ReservationService

```ts
getAll()
getById()
create()
update()
cancel()
confirm()
complete()
```

### RestaurantService

```ts
getAll()
getById()
create()
update()
delete()
changeStatus()
```

### ReviewService

```ts
getAll()
getById()
create()
update()
delete()
```

Mantener esta convención en todos los Services.

## 25. CONSISTENCIA EN SERVICES

Todos los Services deben tener una estructura y convención similares.

Mantener consistencia en:

* Naming.
* Métodos CRUD.
* Exports.
* Uso de `public`.
* Parámetros.
* Retornos.
* DTOs.
* Manejo de errores.
* Comunicación con Stores.
* Organización interna.

No utilizar diferentes nombres para la misma operación.

Evitar:

```ts
RestaurantService.getAll()
ReservationService.getReservations()
ReviewService.fetchReviews()
```

Si las tres representan la misma operación, utilizar:

```ts
getAll()
```

Antes de crear un método nuevo, revisar cómo se llaman operaciones equivalentes en otros Services.

## 26. STORES

* Guardar Stores en `src/stores/`.
* Mantener únicamente estado global o compartido.
* Utilizar `ref` para State.
* Utilizar `computed` para valores derivados.
* No guardar en Store información que únicamente necesita un Component.
* No duplicar el mismo estado en varios Stores.
* Mantener cada Store enfocado en un dominio.
* Solo Services pueden acceder directamente a Stores.

## 27. UTILS

Guardar Utils en `src/utils/`.

Un Util debe contener lógica:

* Técnica.
* Reutilizable.
* Independiente.
* Sin estado propio.
* Sin dependencia directa de Vue.
* Preferiblemente pura.

Utils no deben:

* Contener CRUD.
* Contener lógica de negocio.
* Acceder a Stores.
* Depender de Views.
* Depender de Components.

Ejemplos:

```text
DateFormatUtil
PriceFormatUtil
TimeFormatUtil
```

## 28. SERVICE VS UTIL

Antes de crear una función preguntar:

```text
¿Es una operación o regla del dominio?
-> Service.

¿Es lógica técnica, genérica, reutilizable y sin estado?
-> Util.
```

Ejemplo:

```ts
ReservationService.cancel()
ReviewService.create()
DateFormatUtil.format()
PriceFormatUtil.format()
```

## 29. NOMBRES DE MÉTODOS

Los nombres de métodos deben:

* Expresar claramente una acción.
* Evitar palabras redundantes.
* Evitar repetir el contexto de la clase.
* Mantener consistencia con métodos equivalentes.
* Utilizar verbos claros.

Preferir:

```ts
getAll()
getById()
create()
update()
delete()
cancel()
confirm()
complete()
changeStatus()
format()
validate()
```

Evitar nombres innecesariamente largos como:

```ts
getAllRestaurantsFromRestaurantService()
```

El nombre de la clase ya proporciona contexto.

## 30. ROUTER

* Mantener únicamente navegación, rutas y permisos.
* Cada ruta debe apuntar normalmente a una View.
* Utilizar nombres y paths claros.
* Usar rutas dinámicas cuando corresponda.
* Utilizar `meta` para autenticación, roles y permisos.
* Guards únicamente para navegación y permisos.
* No implementar CRUD.
* No incluir lógica del dominio.

Si necesita información de autenticación:

```text
Router
  |
  v
AuthService
  |
  v
AuthStore
```

Router no accede directamente al Store.

## 31. NAVEGACIÓN INTERNA

Utilizar Vue Router para navegación interna.

Preferir:

```text
RouterLink
router.push()
```

Evitar utilizar:

```html
<a href="">
```

para navegar entre páginas internas de la aplicación.

## 32. AXIOS / HTTP

Mantener la lógica HTTP técnica separada de la lógica del dominio.

La instancia HTTP puede manejar:

* `baseURL`.
* Headers.
* Timeout.
* Token.
* Interceptores.
* Errores HTTP generales.

No incluir operaciones específicas del dominio dentro del archivo HTTP.

Incorrecto:

```ts
http.createReservation()
```

Correcto:

```ts
ReservationService.create()
```

El Service utiliza la infraestructura HTTP cuando corresponda.

## 33. LOCALSTORAGE

* No utilizar `localStorage` dentro de `computed`.
* No repetir lógica de `localStorage` en múltiples archivos.
* Si una acción debe ejecutarse debido al cambio de un valor reactivo, evaluar `watch`.
* Mantener persistencia separada de lógica visual.
* No llenar Components o Views con lógica repetitiva de persistencia.

## 34. REUTILIZACIÓN

Aplicar las siguientes reglas:

```text
Si se repite interfaz:
-> reutilizar o crear Component.

Si se repite lógica técnica:
-> reutilizar o crear Util.

Si se repite lógica del dominio:
-> reutilizar o crear método en Service.

Si ya existe una Interface:
-> reutilizarla.

Si ya existe un DTO:
-> reutilizarlo.

Si ya existe un Service:
-> agregar la operación allí si pertenece al mismo dominio.
```

No crear duplicados.

## 35. NAMING GENERAL

Mantener nombres descriptivos y consistentes.

Views:

```text
HomeView
RestaurantsView
AdminDashboardView
```

Components:

```text
StarRating
StatusBadge
BaseModal
```

Services:

```text
AuthService
RestaurantService
ReservationService
ReviewService
```

Interfaces:

```text
UserInterface
RestaurantInterface
ReservationInterface
ReviewInterface
```

DTOs:

```text
CreateReservationDTO
UpdateReservationDTO
CreateReviewDTO
```

Evitar nombres genéricos como:

```text
data
thing
stuff
other
temp
```

cuando exista un nombre que describa claramente el propósito.

## 36. CONSISTENCIA ENTRE ARCHIVOS

Todos los archivos similares deben parecer escritos por la misma persona o equipo.

Mantener siempre:

* Mismo orden de secciones.
* Mismo estilo de imports.
* Mismo espaciado.
* Mismo criterio de nombres.
* Mismo criterio de tipado.
* Mismo criterio para Props.
* Mismo criterio para Emits.
* Mismo criterio para `ref`.
* Mismo criterio para `computed`.
* Mismo criterio para `watch`.
* Misma estructura de Services.
* Misma estructura de Stores.
* Misma estructura de Utils.

Antes de crear un archivo, revisar otro archivo existente del mismo tipo y seguir su estructura.

## 37. REGLA DE DECISIÓN RÁPIDA

```text
Pantalla completa
-> View.

UI reutilizable
-> Component.

CRUD
-> Service.

Operación o regla de negocio
-> Service.

Estado global o compartido
-> Store.

Lógica técnica reutilizable
-> Util.

Datos específicos de una operación
-> DTO.

Contrato del dominio
-> Interface.

Valor fijo o no reactivo
-> variable normal.

Valor que cambia y afecta UI
-> ref.

Valor derivado de variables reactivas
-> computed.

Acción ejecutada debido a un cambio
-> watch.

Parent envía información
-> Props.

Child informa una acción
-> Emit.
```

## 38. REGLA FINAL

Antes de escribir código:

1. Revisar qué archivos relacionados ya existen.
2. Identificar la capa correcta.
3. Reutilizar antes de crear.
4. Mantener el estilo existente.
5. Mantener el tipado.
6. Mantener las responsabilidades separadas.
7. Mantener nombres consistentes.
8. No repetir el nombre de la clase dentro de los métodos si el contexto ya es evidente.
9. Evitar cambios innecesarios.
10. Mantener todos los archivos visualmente consistentes.

No basta con que el código funcione.

Debe funcionar respetando estas reglas de programación.
