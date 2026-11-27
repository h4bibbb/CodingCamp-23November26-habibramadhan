# Implementation Plan: Expense & Budget Visualizer

## Overview

Deliver the application as a single self-contained `index.html` file at the repository root. All CSS is written in a `<style>` block, all logic in a `<script>` block at the bottom using the IIFE module pattern. Chart.js is loaded from the jsDelivr CDN. No build step, no package manager, no server.

## Tasks

- [x] 1. Scaffold `index.html` with HTML structure and CSS layout
  - Create `index.html` at the repository root with the full HTML5 boilerplate (`<!DOCTYPE html>`, `<meta charset>`, `<meta name="viewport">`, `<title>`).
  - Add the Chart.js `<script>` tag pointing to the jsDelivr CDN inside `<head>`.
  - Write the `<style>` block with the CSS Grid page skeleton (`balance / form chart / list`), Flexbox within each region, responsive breakpoint at `max-width: 767px` (single-column stack), and `overflow-y: auto` on the transaction list region.
  - Add the four main DOM regions: `<header>` for Balance_Display, `<form id="transaction-form">` for Input_Form, `<section id="chart-section">` for Pie_Chart (with `<canvas id="pie-chart">` and an empty-state `<p>`), and `<section id="transaction-list">` for Transaction_List.
  - Apply typographic hierarchy, WCAG 2.1 AA-compliant color scheme, and viewport-width responsiveness from 320 px to 1920 px.
  - _Requirements: 6.2, 6.3, 8.1, 8.2, 8.3, 8.4_

- [x] 2. Implement `StorageModule`
  - [x] 2.1 Write the `StorageModule` IIFE inside the `<script>` block
    - Implement `StorageModule.STORAGE_KEY = 'ebv_transactions'`.
    - Implement `StorageModule.load()`: read from `localStorage`, `JSON.parse`, validate that the result is an array; return `[]` on missing key, parse failure, or unexpected shape.
    - Implement `StorageModule.save(transactions)`: `JSON.stringify` the array and write it to `localStorage`; wrap in `try/catch` and silently swallow quota errors.
    - _Requirements: 5.1, 5.2, 5.3, 5.4_

  - [ ]* 2.2 Write property test for `StorageModule` — round-trip consistency
    - **Property 1: Serialization round-trip**
    - **Validates: Requirements 5.1, 5.2, 5.3, 5.5**

- [x] 3. Implement `TransactionModule`
  - [x] 3.1 Write the `TransactionModule` IIFE
    - Implement `TransactionModule.validate(raw)`: throw a `ValidationError`-shaped object `{ field, message }` for empty/whitespace `name`, missing `category`, non-positive/NaN `amount`.
    - Implement `TransactionModule.create(name, amount, category)`: return a Transaction object `{ id, name, amount, category, createdAt }` using `crypto.randomUUID()` with a `Math.random()` hex fallback.
    - Implement `TransactionModule.remove(transactions, id)`: return a new array with the matching `id` omitted; return the original array unchanged when the ID is not found.
    - Implement `TransactionModule.summarizeByCategory(transactions)`: return `Record<Category, number>` with totals per category.
    - Implement `TransactionModule.total(transactions)`: return the arithmetic sum of all `amount` fields; return `0` for an empty array.
    - _Requirements: 1.3, 1.4, 1.5, 2.5, 3.2, 4.1_

  - [~]* 3.2 Write property test for `TransactionModule` — empty/whitespace name rejection
    - **Property 2: Empty/whitespace input is always rejected**
    - **Validates: Requirements 1.4**

  - [~]* 3.3 Write property test for `TransactionModule` — non-positive amount rejection
    - **Property 3: Non-positive amount is always rejected**
    - **Validates: Requirements 1.5**

  - [~]* 3.4 Write property test for `TransactionModule` — addition increases length by exactly one
    - **Property 4: Transaction addition increases list length by exactly one**
    - **Validates: Requirements 1.3, 2.1**

  - [~]* 3.5 Write property test for `TransactionModule` — deletion is clean
    - **Property 5: Transaction deletion is clean**
    - **Validates: Requirements 2.5, 5.2**

  - [~]* 3.6 Write property test for `TransactionModule` — balance equals sum of amounts
    - **Property 6: Balance equals sum of all amounts**
    - **Validates: Requirements 3.2, 3.3, 3.4, 3.5**

  - [~]* 3.7 Write property test for `TransactionModule` — category summary covers all categories
    - **Property 7: Category summary covers all categories, non-negative**
    - **Validates: Requirements 4.1, 4.2**

- [x] 4. Checkpoint — core logic complete
  - Verify that `StorageModule` and `TransactionModule` are defined in the script and free of syntax errors by opening `index.html` in a browser and checking the console.
  - Ensure all tests pass, ask the user if questions arise.

- [x] 5. Implement `UIModule`
  - [x] 5.1 Write the `UIModule` IIFE
    - Implement `UIModule.renderList(transactions)`: sort by `createdAt` descending, build an HTML string with one row per transaction showing Item Name, `Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR' })`-formatted Amount, Category, and a delete `<button data-id="...">`.  Render an empty-state message when the array is empty.
    - Implement `UIModule.renderBalance(total)`: update the Balance_Display element with the currency-formatted total; show `Rp 0` when total is zero.
    - Implement `UIModule.clearForm()`: reset all Input_Form fields to their default empty state.
    - Implement `UIModule.showFormErrors(errors)`: for each `ValidationError`, append an inline `<span class="error">` below the relevant field.
    - Implement `UIModule.clearFormErrors()`: remove all existing `.error` elements from the form.
    - Implement `UIModule.setChartPlaceholder(visible)`: toggle the visibility of the empty-state `<p>` inside the chart section.
    - _Requirements: 1.4, 1.5, 1.6, 2.1, 2.2, 2.3, 2.4, 3.1, 3.2, 3.5_

  - [~]* 5.2 Write property test for `UIModule` — rendered entry contains all required fields
    - **Property 8: Rendered transaction entry contains all required fields**
    - **Validates: Requirements 2.2, 2.4**

  - [~]* 5.3 Write property test for `UIModule` — reverse-chronological sort order
    - **Property 9: Reverse-chronological sort order**
    - **Validates: Requirements 2.1**

- [x] 6. Implement `ChartModule`
  - [x] 6.1 Write the `ChartModule` IIFE
    - Implement `ChartModule.init(canvasId)`: check for `window.Chart`; if absent, display "Chart unavailable — please check your connection." in the chart placeholder and return early.  Otherwise create a Chart.js pie chart instance on the canvas with labels (Category name + percentage rounded to one decimal place) and an initially empty dataset.
    - Implement `ChartModule.update(summary)`: update the Chart.js instance's `data.labels` and `data.datasets[0].data` with the new category totals and call `chart.update()`; ensure this completes within 100 ms.
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6_

- [x] 7. Implement `App` controller and wire everything together
  - [x] 7.1 Write the `App` IIFE and `init()` bootstrap
    - On `DOMContentLoaded`, call `StorageModule.load()` to hydrate `App.state`.
    - Call `UIModule.renderList(App.state)`, `UIModule.renderBalance(TransactionModule.total(App.state))`, `ChartModule.init('pie-chart')`, and `ChartModule.update(TransactionModule.summarizeByCategory(App.state))`.
    - Call `UIModule.setChartPlaceholder(App.state.length === 0)`.
    - _Requirements: 5.3, 3.1, 4.5, 7.1_

  - [x] 7.2 Implement `App.handleAdd(event)` — form submit handler
    - `event.preventDefault()` and call `UIModule.clearFormErrors()`.
    - Read `name`, `amount`, `category` from the form fields.
    - Call `TransactionModule.validate(raw)`; on error call `UIModule.showFormErrors(errors)` and return.
    - On success, call `TransactionModule.create()`, prepend to `App.state`, call `App._commit()`, and call `UIModule.clearForm()`.
    - Attach the handler to the form's `submit` event.
    - _Requirements: 1.3, 1.4, 1.5, 1.6_

  - [x] 7.3 Implement `App.handleDelete(transactionId)` — delete via event delegation
    - Attach a single `click` listener to the transaction list container.
    - When a click targets a `[data-id]` button, extract the ID and call `TransactionModule.remove(App.state, id)`.
    - Call `App._commit(newTransactions)`.
    - _Requirements: 2.5, 3.3, 3.4_

  - [x] 7.4 Implement `App._commit(newTransactions)`
    - Set `App.state = newTransactions`.
    - Call `StorageModule.save(App.state)`.
    - Call `UIModule.renderList(App.state)`, `UIModule.renderBalance(TransactionModule.total(App.state))`, `ChartModule.update(TransactionModule.summarizeByCategory(App.state))`, and `UIModule.setChartPlaceholder(App.state.length === 0)`.
    - Ensure all UI updates complete within 100 ms (synchronous DOM writes + Chart.js `update()` satisfies this).
    - _Requirements: 3.3, 3.4, 4.3, 4.4, 5.1, 5.2, 7.2_

- [x] 8. Final checkpoint — full application smoke test
  - Open `index.html` directly from the filesystem in Chrome and Firefox.
  - Execute the manual smoke checklist from the design document:
    1. Balance shows `Rp 0`, list is empty, pie chart shows placeholder.
    2. Submit form with valid data — transaction appears at top of list, balance and chart update.
    3. Refresh the page — transaction is restored from `localStorage`.
    4. Delete a transaction — list, balance, and chart all update; item is gone after refresh.
    5. Submit empty form — inline validation errors appear; no transaction is added.
    6. Throttle network (DevTools) to simulate CDN failure — chart placeholder message is displayed.
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP delivery.
- All monetary values use `Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR' })` (e.g., `Rp 150.000`).
- The `ChartModule` percentage label is computed as `(categoryTotal / grandTotal * 100).toFixed(1) + '%'` and injected into Chart.js label strings.
- The `crypto.randomUUID()` fallback is `() => Math.random().toString(36).slice(2) + Date.now().toString(36)`.
- Each task references specific requirements for full traceability; all eight requirements are covered.
- Checkpoints (tasks 4 and 8) validate incremental progress before moving to the next group.
- Property tests (optional `*` sub-tasks) use fast-check and tag each test with `// Feature: expense-budget-visualizer, Property N`.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1"] },
    { "id": 1, "tasks": ["2.1"] },
    { "id": 2, "tasks": ["2.2", "3.1"] },
    { "id": 3, "tasks": ["3.2", "3.3", "3.4", "3.5", "3.6", "3.7"] },
    { "id": 4, "tasks": ["4"] },
    { "id": 5, "tasks": ["5.1"] },
    { "id": 6, "tasks": ["5.2", "5.3", "6.1"] },
    { "id": 7, "tasks": ["7.1"] },
    { "id": 8, "tasks": ["7.2", "7.3", "7.4"] },
    { "id": 9, "tasks": ["8"] }
  ]
}
```
