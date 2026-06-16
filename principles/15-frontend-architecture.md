# Frontend Architecture

**Constraint:** Frontend codebases grow complex fast. State scatters across components, business logic leaks from the server, and components become unmaintainable god-objects mixing data fetching, transformation, and rendering.
**Business Benefit:** Predictable state management reduces bugs. Clear component responsibilities make features faster to build and test. Server-authoritative logic prevents security and correctness gaps.
**Impact:** Every piece of state has a canonical home. Components have a single responsibility. Business logic lives on the server. The UI is a rendering layer.
**Pain Point:** A 1,200-line React component that fetches data, validates permissions, formats prices, manages modals, and renders a table — all in one file; a price calculation on the frontend that differs from the backend calculation; auth state spread across localStorage, cookies, and component state simultaneously.

---

## State Management: Four Categories

Assign every piece of state to exactly one category. Multiple homes for the same state create bugs.

### 1. Server State
Data owned by the backend. Fetched, cached, and synchronized — never duplicated into local component state.

**Examples:** user profile, order list, product catalog, permissions

**Tools:** React Query / TanStack Query, SWR, Apollo Client (GraphQL)

**Rules:**
- Treat server state as a cache — always re-validate from the source of truth
- Do NOT copy server state into `useState` to modify it locally
- Optimistic updates are allowed, but must reconcile with the server response
- Permissions from the server must be re-verified server-side on every action, not only checked locally

```typescript
// Correct: server state via React Query
const { data: user } = useQuery({ queryKey: ['user'], queryFn: fetchUser })

// Incorrect: copying server state into local state
const [user, setUser] = useState(null)
useEffect(() => { fetchUser().then(setUser) }, [])
```

### 2. Client State
Transient UI state that has no meaning to the server and does not need to persist across page loads.

**Examples:** modal open/close, accordion expanded, active tab, loading spinner, hover/focus state

**Tools:** `useState`, `useReducer`, Zustand, Jotai

**Rules:**
- Keep client state as local as possible — in the component that owns it
- Do NOT lift purely local UI state to a global store
- Do NOT persist client state to localStorage unless it genuinely needs to survive a page reload

### 3. URL State
State that a user should be able to share, bookmark, or navigate back to.

**Examples:** search query, active filters, pagination page, selected item ID, tab (when it should be linkable)

**Tools:** URL search params, router state

**Rules:**
- URL state is the source of truth for filters and search — never duplicate into component state
- Parse URL params at the page level, not in deeply nested components
- Use structured URL schemas: `/orders?status=pending&page=2` not `/orders?q=eyJzdGF0dXMiOiJwZW5kaW5nIn0=`

### 4. Form State
Temporary input values and validation feedback during user input. Lives only until form submission.

**Examples:** input field values, validation messages, dirty/touched flags, submission status

**Tools:** React Hook Form, Formik, uncontrolled inputs

**Rules:**
- Form state is ephemeral — reset on submission, never persist to global store
- Client-side validation is convenience only; server-side validation is required (see `principles/07-validation-data-integrity.md`)
- Do not re-implement business validation rules on the frontend — call the server

---

## Component Layering

Separate components by responsibility. Each layer has one job.

```
Page / Route Component
  ↓ (composes)
Feature / Smart Component
  ↓ (passes data as props)
UI / Presentational Component
  ↓ (renders)
Design System / Base Component
```

### Page / Route Component
- **Responsibility:** owns data fetching and routing concerns for a route
- **Must contain:** `useQuery`/`useMutation` calls, route params parsing, page-level error/loading boundaries
- **Must not contain:** business logic, complex conditional rendering, direct DOM manipulation

### Feature / Smart Component
- **Responsibility:** orchestrates behavior for a user-facing feature (e.g., OrderCheckout, UserProfileEditor)
- **Must contain:** interaction handlers, optimistic update logic, feature-specific state
- **Must not contain:** layout, styling, hardcoded strings

### UI / Presentational Component
- **Responsibility:** renders a visual element given props; no data fetching, no side effects
- **Must contain:** JSX, conditional class application, accessible markup
- **Must not contain:** `useQuery`, `fetch`, business rules, permission checks

### Design System / Base Component
- **Responsibility:** reusable, style-only building blocks (Button, Input, Card, Modal)
- **Must contain:** accessible defaults (ARIA roles, keyboard handlers), style variants
- **Must not contain:** business rules, data fetching, application-specific behavior

---

## Forbidden Frontend Patterns

### Business Logic Leaks (see `principles/06-backend-business-logic.md`)
```typescript
// FORBIDDEN — pricing on the frontend
const total = items.reduce((sum, item) => sum + item.price * item.qty * 0.9, 0)

// FORBIDDEN — permission enforcement on the frontend only
if (user.role === 'admin') { showDeleteButton() }

// FORBIDDEN — business rule in frontend code
const isEligible = user.orderCount > 5 && user.loyaltyPoints >= 100
```

### Authentication and Session Anti-Patterns (see `principles/09-security-checklist.md`)
```typescript
// FORBIDDEN — auth token in localStorage
localStorage.setItem('auth_token', token)

// FORBIDDEN — relying only on frontend permission check
if (jwt.role === 'admin') { callSensitiveEndpoint() }
```

### State Anti-Patterns
```typescript
// FORBIDDEN — prop drilling more than 2 levels deep
<Page>
  <Section user={user}>
    <Panel user={user}>
      <Widget user={user} />  ← prop drilled to level 3+

// FORBIDDEN — duplicated server state in local state
const [items, setItems] = useState([])
useEffect(() => { fetchItems().then(setItems) }, [])

// FORBIDDEN — global store for local UI state
store.dispatch(setModalOpen(true))  ← modal state in Redux/Zustand
```

---

## Accessibility Rules

These are not optional. They are part of the definition of "complete" for a UI change.

### Required on every interactive element
- Semantic HTML first: `<button>` for clicks, `<a>` for navigation, `<input>` for inputs
- `aria-label` or visible text label on all interactive elements with no visible text
- Keyboard reachable: all interactive elements accessible via Tab key
- Focus visible: do not use `outline: none` without a custom focus indicator replacement

### Required on every form
- Every input has a `<label>` element associated via `for`/`htmlFor` (not just placeholder text)
- Error messages are associated with the input via `aria-describedby`
- Required fields are marked with `aria-required="true"`

### Required on every dynamic content update
- Content loaded asynchronously after page load: use `aria-live` or focus management
- Modal dialogs: trap focus within modal, return focus to trigger on close, `role="dialog"` with `aria-modal="true"`
- Loading states: use `aria-busy="true"` on the region being updated

### Color and contrast
- Text contrast ratio ≥ 4.5:1 against background (WCAG AA)
- Do not use color alone to convey meaning (always add an icon or text label)

### When an agent writes new UI code
- Add `aria-label` or verify a visible label exists on all interactive elements created
- Use semantic HTML elements before reaching for a `div` with an `onClick`
- Note in post-task output if a new modal or dynamic region was added that needs focus management

---

## Code Organization

```
src/
├── pages/              # Page/route components — one per route
├── features/           # Feature-scoped smart components and hooks
│   └── orders/
│       ├── components/ # UI components used only by this feature
│       ├── hooks/      # useOrderList, useOrderMutation
│       └── api.ts      # fetch functions for order endpoints
├── components/         # Shared UI/presentational components
├── design-system/      # Base components (Button, Input, Card)
├── hooks/              # Shared hooks (useDebounce, useWindowSize)
├── lib/                # Utility functions (formatters, parsers, date helpers)
└── types/              # TypeScript types and interfaces
```

**Rules:**
- A feature-scoped component must not import from another feature directory
- Shared components must not import from feature directories
- Page components import from features and shared components only
- `lib/` contains pure functions only — no React imports, no side effects

---

## Agent Rules

- When writing a new component → classify it (Page/Feature/UI/Design System) and enforce that layer's constraints
- When state is being added → classify it (server/client/URL/form) and place it in the correct home
- When fetching data inside a non-page component → flag: data fetching belongs in page or feature layer
- When a permission check exists only on the frontend → flag: this is a business logic leak; see `principles/06-backend-business-logic.md`
- When writing an interactive element → verify a label or `aria-label` is present
- When adding a modal or dynamic region → note that focus management and `aria-live` regions need verification
- When component exceeds 80 lines → trigger the UI component soft warning; apply the cohesion test (one verb-noun pair?); flag split at end of task if justified
