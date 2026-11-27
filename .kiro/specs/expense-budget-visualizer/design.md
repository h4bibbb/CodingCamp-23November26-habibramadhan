# Design Document

## Overview

The Expense & Budget Visualizer is delivered as a **single self-contained HTML file** (`index.html`). All CSS lives in a `<style>` block and all application logic lives in a `<script>` block at the bottom of the file. The only external dependency is Chart.js, loaded from the jsDelivr CDN at runtime.

The application is entirely client-side: there is no server, no build step, no package manager, and no runtime install. Opening the file in any modern browser is sufficient to run the app.

### Key design decisions

| Decision | Rationale |
|---|---|
| Single HTML file | Satisfies Requirement 6.2 (zero-install, filesystem-openable delivery). |
| Vanilla JS modules via IIFE pattern | No `import/export` or bundler needed; each module is a plain object returned by an immediately-invoked function. |
| Chart.js via jsDelivr CDN | Satisfies Requirement 4.6; avoids any local package. |
| `localStorage` for persistence | Satisfies Requirement 5; works in all target browsers with no server. |
| CSS Grid + Flexbox layout | Provides a responsive layout from 320 px to 1920 px (Requirement 8.4) without a CSS framework. |

---

## Architecture

The application follows a **layered, event-driven architecture** with four logical modules separated inside the single `<script>` block. Modules communicate exclusively through a lightweight central `App` controller that owns the canonical transaction state.

```mermaid
flowchart TD
    User["User Interaction\n(form submit / delete button)"]
    App["App Controller\n(owns state: Transaction[])\n(orchestrates modules)"]
    StorageModule["StorageModule\n(read / write localStorage)"]
    TransactionModule["TransactionModule\n(validate / create / delete)"]
    UIModule["UIModule\n(render list / balance / empty states)"]
    ChartModule["ChartModule\n(render / update pie chart)"]
    LocalStorage[("localStorage\n'ebv_transactions'")]
    CDN["jsDelivr CDN\n(Chart.js)"]

    User -->|DOM event| App
    App -->|validate + mutate| TransactionModule
    TransactionModule -->|returns new state| App
    App -->|persist| StorageModule
    StorageModule <-->|JSON serialize / deserialize| LocalStorage
    App -->|render| UIModule
    App -->|update chart| ChartModule
    CDN -->|script load| ChartModule
```

### Startup sequence

1. Browser parses the HTML and loads the Chart.js `<script>` from CDN.
2. The app `<script>` block runs after DOM content is loaded (`DOMContentLoaded`).
3. `StorageModule.load()` reads and deserializes transactions from `localStorage`.
4. `App.init(transactions)` sets state and calls `UIModule.renderAll()` and `ChartModule.render()`.
5. Event listeners are attached to the Input_Form and delegated delete controls.

---

## Components and Interfaces

### Module: `StorageModule`

Responsible for all interactions with `window.localStorage`.

```js
StorageModule = {
  STORAGE_KEY: 'ebv_transactions',   // consistent key (Req 5.1–5.2)

  // Returns Transaction[] — empty array on missing / malformed data (Req 5.4)
  load(): Transaction[],

  // Serializes and writes the full array; no return value
  save(transactions: Transaction[]): void,
}
```

### Module: `TransactionModule`

Pure functions; no DOM access. All state mutations return new arrays (no mutation of inputs).

```js
TransactionModule = {
  // Validates raw form data; throws ValidationError with field details on failure (Req 1.4–1.5)
  validate(raw: { name: string, amount: string, category: string }): void,

  // Creates and returns a new Transaction object (Req 1.3)
  create(name: string, amount: number, category: Category): Transaction,

  // Returns a new array with the matching id removed (Req 2.5)
  remove(transactions: Transaction[], id: string): Transaction[],

  // Computes per-category totals for chart data
  summarizeByCategory(transactions: Transaction[]): Record<Category, number>,

  // Computes the grand total amount
  total(transactions: Transaction[]): number,
}
```

### Module: `UIModule`

Owns all DOM reads and writes except the canvas chart.

```js
UIModule = {
  // Renders the full transaction list; handles empty state (Req 2.1–2.4)
  renderList(transactions: Transaction[]): void,

  // Updates the Balance_Display text (Req 3.2)
  renderBalance(total: number): void,

  // Clears and resets the Input_Form (Req 1.6)
  clearForm(): void,

  // Shows inline validation errors next to relevant fields (Req 1.4–1.5)
  showFormErrors(errors: ValidationError[]): void,

  // Clears any displayed validation errors
  clearFormErrors(): void,

  // Shows / hides the pie chart empty-state placeholder (Req 4.5)
  setChartPlaceholder(visible: boolean): void,
}
```

### Module: `ChartModule`

Owns the Chart.js instance and the `<canvas>` element.

```js
ChartModule = {
  // Creates the Chart.js pie chart instance; called once on init
  init(canvasId: string): void,

  // Updates chart data with new category totals; re-renders within 100 ms (Req 4.1–4.4)
  update(summary: Record<Category, number>): void,
}
```

### App Controller

```js
App = {
  state: Transaction[],  // single source of truth

  // Bootstraps the app; called on DOMContentLoaded
  init(): void,

  // Handles Input_Form submit event (Req 1.3–1.6)
  handleAdd(event: SubmitEvent): void,

  // Handles click on delete control via event delegation (Req 2.5)
  handleDelete(transactionId: string): void,

  // Persists + re-renders after any state change
  _commit(newTransactions: Transaction[]): void,
}
```

---

## Data Models

### `Transaction`

```js
{
  id: string,         // crypto.randomUUID() — unique, stable across reload
  name: string,       // non-empty item description
  amount: number,     // positive float; stored as a number, not a string
  category: Category, // 'Food' | 'Transport' | 'Fun'
  createdAt: number,  // Date.now() timestamp (ms since epoch); used for sort order
}
```

### `Category` (enumeration)

```js
Category = 'Food' | 'Transport' | 'Fun'
```

### `ValidationError`

```js
{
  field: 'name' | 'amount' | 'category',
  message: string,
}
```

### `localStorage` schema

- **Key:** `ebv_transactions`
- **Value:** `JSON.stringify(Transaction[])`
- On parse failure (malformed JSON, unexpected shape), the app silently resets to `[]`.

---

## UI Layout Design

The layout uses **CSS Grid** at the page level and **Flexbox** within individual regions.

### Wireframe (desktop ≥ 768 px)

```
┌─────────────────────────────────────────────┐
│              Balance Display                 │  ← full width header card
├──────────────────────┬──────────────────────┤
│                      │                      │
│     Input Form       │     Pie Chart        │
│                      │                      │
├──────────────────────┴──────────────────────┤
│              Transaction List               │  ← full width, scrollable
└─────────────────────────────────────────────┘
```

### Mobile (< 768 px)

All four regions stack vertically in a single column: Balance → Input Form → Pie Chart → Transaction List.

### CSS Grid skeleton

```css
.app-grid {
  display: grid;
  grid-template-areas:
    "balance  balance"
    "form     chart"
    "list     list";
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

@media (max-width: 767px) {
  .app-grid {
    grid-template-areas:
      "balance"
      "form"
      "chart"
      "list";
    grid-template-columns: 1fr;
  }
}
```

### Region responsibilities

| Region | Element | Key behavior |
|---|---|---|
| Balance Display | `<header>` / `<div>` with `grid-area: balance` | Always visible; updates reactively. |
| Input Form | `<form>` with `grid-area: form` | Inline validation errors; clears on success. |
| Pie Chart | `<section>` with `grid-area: chart` | Contains `<canvas>` and an overlapping placeholder `<p>` for empty state. |
| Transaction List | `<section>` with `grid-area: list` | `overflow-y: auto`; each row has a delete button. |

### Currency formatting

All monetary values are formatted with `Intl.NumberFormat` using the `'id-ID'` locale and `IDR` currency style (e.g., `Rp 150.000`), consistent throughout Balance_Display and Transaction_List entries.

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Serialization round-trip

*For any* valid array of Transaction objects, serializing it to JSON and then deserializing it back SHALL produce an array equivalent to the original — same length, same field values, same order.

**Validates: Requirements 5.1, 5.2, 5.3, 5.5**

### Property 2: Empty/whitespace input is always rejected

*For any* string composed entirely of whitespace characters (including the empty string), passing it as the `name` field to `TransactionModule.validate()` SHALL throw a `ValidationError` for the `name` field, and the transaction list SHALL remain unchanged.

**Validates: Requirements 1.4**

### Property 3: Non-positive amount is always rejected

*For any* numeric value that is zero or negative (including NaN and negative floats), passing it as the `amount` field to `TransactionModule.validate()` SHALL throw a `ValidationError` for the `amount` field, and the transaction list SHALL remain unchanged.

**Validates: Requirements 1.5**

### Property 4: Transaction addition increases list length by exactly one

*For any* valid transaction and any existing transaction array, calling `TransactionModule.create()` and appending the result SHALL produce an array whose length is exactly one greater than the original, and that contains the new transaction as its last element before re-sorting.

**Validates: Requirements 1.3, 2.1**

### Property 5: Transaction deletion is clean

*For any* transaction array and any transaction ID present in that array, calling `TransactionModule.remove()` SHALL return a new array that does not contain any entry with that ID, with all other entries unchanged.

**Validates: Requirements 2.5, 5.2**

### Property 6: Balance equals sum of all amounts

*For any* transaction array, the value computed by `TransactionModule.total()` SHALL equal the arithmetic sum of the `amount` field of every transaction in the array.

**Validates: Requirements 3.2, 3.3, 3.4, 3.5**

### Property 7: Category summary covers all categories, non-negative

*For any* transaction array, every category returned by `TransactionModule.summarizeByCategory()` SHALL have a non-negative total, and the sum of all category totals SHALL equal the grand total.

**Validates: Requirements 4.1, 4.2**

### Property 8: Rendered transaction entry contains all required fields

*For any* valid Transaction object, the HTML string produced by `UIModule.renderList()` for that entry SHALL contain the item name, the currency-formatted amount, the category, and a delete control element.

**Validates: Requirements 2.2, 2.4**

### Property 9: Reverse-chronological sort order

*For any* array of Transaction objects with distinct `createdAt` timestamps, the list displayed by `UIModule.renderList()` SHALL present the transactions in descending `createdAt` order (most recent first).

**Validates: Requirements 2.1**

---

## Error Handling

| Scenario | Behavior |
|---|---|
| `localStorage` read fails (SecurityError, corrupted JSON) | Catch the error; initialize with `[]`; no user-visible error message (Req 5.4). |
| `localStorage` write fails (quota exceeded) | Catch and silently ignore — the in-memory state remains correct; the user is not blocked. |
| Chart.js CDN fails to load | The `ChartModule.init()` call checks for `window.Chart`; if absent, the chart region shows the placeholder text "Chart unavailable — please check your connection." |
| Input validation failure | `UIModule.showFormErrors()` renders an inline error message below each failing field. The form is not submitted; no transaction is created. |
| Submitting with valid data | Errors are cleared by `UIModule.clearFormErrors()` before processing. |
| Deleting a non-existent ID | `TransactionModule.remove()` returns the original array unchanged — no crash, no UI change. |
| `crypto.randomUUID()` absent (older browser) | Falls back to a simple `Math.random()` hex string for ID generation. |

---

## Testing Strategy

### Unit tests

Unit tests cover specific examples and edge cases for the pure logic modules.

**`TransactionModule` unit tests:**
- `validate()` rejects empty name, whitespace-only name, zero amount, negative amount, NaN amount.
- `validate()` accepts valid inputs with all three categories.
- `create()` returns an object with the correct shape and values.
- `remove()` removes exactly the specified ID and leaves others intact.
- `remove()` returns the original array when the ID does not exist.
- `total()` returns `0` for an empty array.
- `summarizeByCategory()` returns correct per-category totals with mixed data.

**`StorageModule` unit tests:**
- `load()` returns `[]` when `localStorage` is empty.
- `load()` returns `[]` when `localStorage` contains malformed JSON.
- `save()` / `load()` round-trip produces an equivalent array.
- `save()` overwrites previous data on second call.

### Property-based tests

Property tests use [fast-check](https://github.com/dubzzz/fast-check), configured with a minimum of 100 iterations per property. Each property test references the design property it validates via a comment tag.

**Tag format:** `// Feature: expense-budget-visualizer, Property N: <property_text>`

| Design Property | Test description |
|---|---|
| Property 1 | `save` then `load` produces equivalent Transaction array for any valid array. |
| Property 2 | Any whitespace-only string always fails `validate()` on the `name` field. |
| Property 3 | Any non-positive number always fails `validate()` on the `amount` field. |
| Property 4 | Adding any valid transaction increases array length by exactly one. |
| Property 5 | Removing by ID never leaves the target ID in the resulting array. |
| Property 6 | `total()` always equals the arithmetic sum of `amount` fields. |
| Property 7 | Category totals are non-negative and sum to the grand total. |
| Property 8 | Rendered HTML for any transaction contains name, formatted amount, category, and delete control. |
| Property 9 | For any array with distinct timestamps, rendered order is strictly descending by `createdAt`. |

### Integration / smoke tests

Since the application runs in a browser with no backend, integration testing is done via a small manual checklist or a Playwright script operating against the HTML file:

1. Open `index.html` — Balance shows `Rp 0`, list is empty, pie chart shows placeholder.
2. Submit the form with valid data — transaction appears at top of list, balance and chart update.
3. Refresh the page — previously added transaction is restored from `localStorage`.
4. Delete a transaction — list, balance, and chart all update; item is gone after refresh.
5. Submit empty form — inline validation errors appear; no transaction is added.
6. Throttle network to simulate CDN failure — chart placeholder message is displayed.
