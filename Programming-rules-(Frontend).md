# Programming and Architecture Rules

These rules are mandatory for all code created, modified, or refactored in the project.

Before writing new code, developers must review the related existing files and follow the same conventions for structure, naming, typing, and organization.

---

## 1. General Principles and Best Practices

- **Single Responsibility Principle (SRP):** Each file, class, or function must have one clear purpose. Responsibilities from different layers must not be mixed.
- **Reusability (DRY):** Reuse existing Interfaces, DTOs, Services, Components, and Utils instead of creating duplicate implementations.
- **Clean Code:** Remove dead code, unused variables, and unnecessary imports.
- **Readability:** Keep code easy to read by separating logical blocks and avoiding overly complex conditions or multiple operations on the same line.
- **Comments:** Do not comment obvious code. Prefer descriptive names. In large Templates, use comments only to separate important structural sections such as `<!-- Header -->` or `<!-- Filters -->`.
- **Consistency:** Files of the same type must follow the same structure, spacing, typing, and naming conventions.

---

## 2. Architecture and Layer Responsibilities

The application is divided into the following layers:

- **`views/`:** Complete application screens, such as `HomeView.vue`. Views may manage local screen state, organize Components, and call Services. They must not implement CRUD operations or access Stores directly.

- **`components/`:** Reusable UI elements. Components receive data through Props and communicate actions through Emits. They must not access Stores directly, perform CRUD operations, or contain domain logic.

- **`services/`:** Responsible for CRUD operations and domain logic. Services are the only layer allowed to access Stores directly. They must not contain visual code.

- **`stores/`:** Contain global or shared application state. Each Store must focus on one domain. Use `ref` for reactive state and `computed` for derived state.

- **`utils/`:** Contain reusable, stateless technical logic, such as date or price formatting. Utils must not contain domain logic, access Stores, or depend directly on Views or Components.

- **`dtos/`:** Contain the data required by a specific operation.

- **`interfaces/`:** Define domain contracts and data structures.

- **`router/`:** Handles routes, navigation, authentication checks, roles, and permissions. It must not contain CRUD or domain logic.

- **HTTP / Axios:** The shared HTTP configuration handles technical concerns such as `baseURL`, headers, tokens, timeouts, interceptors, and general HTTP errors. Domain-specific API operations belong in Services.

### Allowed Communication Flow

```text
View / Component -> Service -> Store

Router -> AuthService -> AuthStore
```

Direct Store access from the following layers is not allowed:

```text
View -> Store
Component -> Store
Router -> Store
```

For internal navigation, use:

```text
RouterLink
router.push()
```

Do not use `<a href="">` for navigation between internal application pages.

---

## 3. Naming Conventions

Use clear, specific, and descriptive names.

Avoid generic names such as:

```text
data
temp
thing
stuff
other
```

when a more descriptive name can be used.

### Views

Use PascalCase and end the name with `View`.

```text
HomeView.vue
RestaurantsView.vue
AdminDashboardView.vue
```

### Components

Use PascalCase.

```text
StarRating.vue
StatusBadge.vue
BaseModal.vue
```

### Services

Use names that identify the domain.

```text
AuthService
RestaurantService
ReservationService
ReviewService
```

### Service Methods

The Service name already provides the domain context, so method names must describe only the action.

For example, inside `RestaurantService`:

Correct:

```ts
getAll()
getById()
create()
update()
delete()
changeStatus()
```

Avoid:

```ts
getRestaurants()
getRestaurantById()
createRestaurant()
updateRestaurant()
deleteRestaurant()
changeRestaurantStatus()
```

Use the same names for equivalent CRUD operations across all Services:

```ts
getAll()
getById()
create()
update()
delete()
```

Use a different verb only when the operation represents a specific action.

For example:

```ts
cancel()
confirm()
complete()
changeStatus()
```

---

## 4. TypeScript Typing

TypeScript typing must be used consistently.

- Avoid `any`.
- Type function parameters.
- Type important function return values.
- Type Props and Emits.
- Type domain-related structures.
- Use type inference when the type is already clear.
- Do not add redundant types unnecessarily.
- Use specific types when only a limited set of values is valid.

### Interfaces

Store Interfaces in:

```text
src/interfaces/
```

Use them for objects, contracts, and domain entities.

Example:

```ts
export interface UserInterface {
  id: number;
  name: string;
  role: UserRole;
}
```

Naming examples:

```text
UserInterface
RestaurantInterface
ReservationInterface
ReviewInterface
```

### Types

Use `type` mainly for unions, literals, states, roles, and limited sets of values.

Example:

```ts
type UserRole = 'client' | 'admin';

type Rating = 1 | 2 | 3 | 4 | 5;
```

If a `type` belongs directly to an Interface, it may remain in the same file.

### DTOs

Store DTOs in:

```text
src/dtos/
```

Use a DTO when an operation requires several related values.

Prefer:

```ts
create(dto: CreateReservationDTO)
```

Instead of passing many individual parameters.

Example DTO names:

```text
LoginDTO
CreateReviewDTO
CreateReservationDTO
UpdateRestaurantDTO
```

### Type-only Imports

When an import is used only as a TypeScript type, use `import type`.

```ts
import type { Rating } from '@/interfaces/ReviewInterface';
```

---

## 5. Imports

Imports must follow the same organization across the project.

- Separate external and internal imports.
- Keep each group in alphabetical order.
- Separate the groups with a blank line.
- Remove unused imports.
- Use `import type` when the import is only used as a type.

Example:

```ts
import { defineStore } from 'pinia';
import { computed, ref } from 'vue';

import type { UserInterface } from '@/interfaces/UserInterface';
import { AuthService } from '@/services/AuthService';
```

---

## 6. Vue Reactivity and Local State

Use the following rules when deciding how a value should be handled.

### Normal Variable

Use a normal variable when Vue does not need to track its value.

Example:

```ts
const maxStars = 5;
```

### `ref`

Use `ref` when a value can change and that change must update the UI.

Example:

```ts
const selectedRating = ref<Rating>(1);
```

### `computed`

Use `computed` only for values derived from reactive data.

Example:

```ts
const fullName = computed(() => {
  return `${firstName.value} ${lastName.value}`;
});
```

A `computed` value must not produce side effects.

Do not use `computed` for:

- API calls.
- Writing to `localStorage`.
- Modifying other reactive values.
- Creating, updating, or deleting records.
- Redirecting the user.

### `watch`

Use `watch` when an action must happen because a reactive value changed.

Examples include:

- Calling an API.
- Saving information to `localStorage`.
- Running validation.
- Redirecting the user.

Do not use `watch` only to calculate derived data.

The decision can be summarized as:

```text
Vue does not need to track the value
-> normal variable

The value changes and affects the UI
-> ref

The value is calculated from reactive data
-> computed

An action must run because reactive data changed
-> watch
```

---

## 7. Component Communication

### Props: Parent -> Child

Use Props to send information from a Parent to a Child.

Rules:

- Type all Props.
- Send only the data required by the Child.
- Do not modify Props directly inside the Child.

Example:

```ts
interface Props {
  rating: Rating;
  readonly?: boolean;
}

const props = defineProps<Props>();
```

### Emits: Child -> Parent

Use Emits to communicate actions from a Child to a Parent.

The Child reports what happened, while the Parent decides what to do with that information.

Example:

```ts
const emit = defineEmits<{
  change: [rating: Rating];
}>();

emit('change', rating);
```

Communication flow:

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

---

## 8. Vue File Organization

Use the same order inside the `<script setup>` block whenever the corresponding sections are required.

Do not create empty sections.

```ts
// 1. External imports

// 2. Internal imports

// 3. Props

// 4. Emits

// 5. Normal variables

// 6. Reactive variables

// 7. Computed

// 8. Selectors

// 9. Watchers

// 10. Methods

// 11. Lifecycle hooks
```

Example:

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

// Normal variables
const maxStars = 5;

// Reactive variables
const selectedRating = ref<Rating>(1);

// Computed
const isMaximumRating = computed(() => {
  return selectedRating.value === maxStars;
});

// Methods
function selectRating(rating: Rating): void {
  emit('change', rating);
}
</script>
```

---

## 9. Quick Decision Guide

Use this guide to determine where code belongs:

```text
Complete application screen
-> View

Reusable UI
-> Component

CRUD operation or domain rule
-> Service

Global or shared state
-> Store

Reusable stateless technical logic
-> Util

Data required by a specific operation
-> DTO

Domain contract or data structure
-> Interface

Non-reactive value
-> normal variable

Reactive value that affects the UI
-> ref

Value derived from reactive data
-> computed

Action triggered by a reactive change
-> watch

Parent sends data to Child
-> Props

Child reports an action to Parent
-> Emits
```