# jQuery → Vue 3 Migration Exercise

## 📁 Structure
- `legacy/index.html` — The original jQuery app (Employee Directory table)
- `vue-starter/index.html` — Skeleton with TODO comments and hints
- `vue-solution/index.html` — Complete Vue 3 solution

## 🎯 The Exercise
Migrate a jQuery Employee Directory table into a Vue 3 Composition API app.

### Features to migrate:
1. **Search filtering** (by name/role)
2. **Dropdown filters** (department, status)
3. **Column sorting** (click headers, toggle asc/desc)
4. **Add employee** form (toggle visibility, form binding, validation)
5. **Delete employee** (with confirmation)
6. **Toggle status** (active/inactive)
7. **Dynamic counts** ("X of Y employees")

### Key Vue 3 concepts tested:
- `ref()` and `reactive()` for state
- `v-model` for two-way binding
- `v-for` with `:key` for list rendering
- `v-show` / `v-if` for conditional rendering
- `computed()` for derived data (filtering, sorting, department list)
- `@click` event handling
- Dynamic `:class` binding
- Template expressions

## 🚀 How to use
Just open any `index.html` in a browser — no build tools needed.
All three files use CDN scripts (jQuery or Vue 3).
