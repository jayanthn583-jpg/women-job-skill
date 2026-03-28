# Design Document: Women Job & Skill Opportunities App

## Overview

The Women Job & Skill Opportunities App is a mobile-friendly application built with React Native (Expo) that helps women discover job opportunities and skill development courses. The app uses static hardcoded data, requires no backend or device hardware, and runs fully in Expo Go / web preview mode.

Key design goals:
- Simple, single-bundle app with no network calls at runtime
- Card-based UI with category filtering and keyword search
- Two-screen navigation (Jobs, Courses) via a persistent bottom tab bar
- Runs on Expo Go (iOS/Android) and Expo web preview without Android Studio

Technology choices:
- **React Native + Expo** — cross-platform mobile framework that supports web preview out of the box
- **Expo Router** (file-based routing) — provides the tab navigator with minimal boilerplate
- **TypeScript** — type safety for data models and component props
- **No external state management library** — React `useState` / `useMemo` is sufficient for this scope

---

## Architecture

The app follows a flat, component-driven architecture with no server layer.

```mermaid
graph TD
    A[App Entry _layout.tsx] --> B[Tab Navigator]
    B --> C[Jobs Screen]
    B --> D[Courses Screen]
    C --> E[SearchBar]
    C --> F[CategoryFilter]
    C --> G[ListingCard - Job]
    D --> E2[SearchBar]
    D --> F2[CategoryFilter]
    D --> H[ListingCard - Course]
    I[Static Data Module] --> C
    I --> D
```

Data flow is unidirectional:
1. Static data is imported at module load time.
2. Each screen holds `searchQuery` and `selectedCategory` in local state.
3. A `useMemo` hook derives the filtered list from state + static data.
4. The filtered list is rendered as a `FlatList` of `ListingCard` components.

---

## Components and Interfaces

### Screen Components

#### `JobsScreen`
- Renders `SearchBar`, `CategoryFilter`, and a `FlatList` of job `ListingCard`s.
- Manages `searchQuery: string` and `selectedCategory: string` state.
- Derives `filteredJobs` via `useMemo`.
- Shows `EmptyState` when `filteredJobs` is empty.

#### `CoursesScreen`
- Same structure as `JobsScreen` but operates on `Course` data.
- Categories limited to `["All", "Skill Courses"]`.

### Shared UI Components

#### `SearchBar`
```ts
interface SearchBarProps {
  value: string;
  onChangeText: (text: string) => void;
  placeholder?: string;
}
```

#### `CategoryFilter`
```ts
interface CategoryFilterProps {
  categories: string[];
  selected: string;
  onSelect: (category: string) => void;
}
```

#### `ListingCard`
```ts
interface ListingCardProps {
  item: JobListing | CourseListing;
  type: 'job' | 'course';
}
```

#### `EmptyState`
```ts
interface EmptyStateProps {
  message?: string; // defaults to "No results found"
}
```

### Navigation

Expo Router tab layout (`app/(tabs)/_layout.tsx`) provides the persistent `Navigation_Bar` with two tabs: **Jobs** and **Courses**. The active tab is highlighted automatically by the tab navigator.

---

## Data Models

### `JobListing`

```ts
interface JobListing {
  id: string;
  title: string;
  company: string;
  location: string;
  description: string;
  category: 'IT Jobs' | 'Part-time Jobs' | 'Remote Jobs';
}
```

### `CourseListing`

```ts
interface CourseListing {
  id: string;
  name: string;
  duration: string;   // e.g. "4 weeks"
  description: string;
  category: 'Skill Courses';
}
```

### Static Data (`data/staticData.ts`)

```ts
export const JOB_LISTINGS: JobListing[] = [ /* minimum 6 records */ ];
export const COURSE_LISTINGS: CourseListing[] = [ /* minimum 4 records */ ];
```

All records are defined inline — no file I/O or network calls.

### Filtering Logic

```ts
// Shared pure function used by both screens
function filterListings<T extends { category: string }>(
  items: T[],
  category: string,
  query: string,
  searchFields: (item: T) => string[]
): T[] {
  const q = query.trim().toLowerCase();
  return items.filter(item => {
    const categoryMatch = category === 'All' || item.category === category;
    const searchMatch = q === '' || searchFields(item).some(f => f.toLowerCase().includes(q));
    return categoryMatch && searchMatch;
  });
}
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Card renders all required display fields

*For any* `JobListing`, the rendered `ListingCard` output must contain the job title, company name, location, and description. *For any* `CourseListing`, the rendered `ListingCard` output must contain the course name, duration, and description.

**Validates: Requirements 1.2, 2.1**

---

### Property 2: Category filter returns only matching items

*For any* list of listings and any selected category (including "All"), the result of `filterListings` must contain only items whose `category` field equals the selected category — except when the selected category is "All", in which case all items are returned unchanged.

**Validates: Requirements 3.3, 3.4, 3.5**

---

### Property 3: Search filter returns only items containing the query (case-insensitive)

*For any* list of listings and any non-empty search query string, the result of `filterListings` must contain only items where at least one of the designated search fields (title/company/description for jobs; name/description for courses) contains the query string in a case-insensitive comparison. When the query is empty, no additional filtering beyond the active category is applied.

**Validates: Requirements 4.3, 4.4, 4.5**

---

### Property 4: Empty result set triggers "No results found" message

*For any* screen state where the derived filtered list is empty, the rendered output must include the "No results found" message and must not render any `ListingCard` components.

**Validates: Requirements 4.6**

---

## Error Handling

Since the app uses only static in-memory data and no network or device APIs, the error surface is minimal:

| Scenario | Handling |
|---|---|
| Static data array is empty | `EmptyState` component renders "No results found" — same path as a zero-result filter |
| Invalid/undefined `category` prop passed to `CategoryFilter` | Defaults to `"All"` via prop default value |
| `ListingCard` receives `undefined` item | TypeScript compile-time prevention; no runtime guard needed |
| Search query contains regex special characters | Plain `String.prototype.includes()` is used (not regex), so no escaping needed |

No network error handling, authentication errors, or async loading states are required.

---

## Testing Strategy

### Dual Testing Approach

Both unit tests and property-based tests are used together for comprehensive coverage.

- **Unit tests** cover specific examples, static data shape, navigation behavior, and edge cases.
- **Property-based tests** verify universal correctness of the filtering and rendering logic across many generated inputs.

### Property-Based Testing Library

Use **[fast-check](https://github.com/dubzzz/fast-check)** (TypeScript/JavaScript). Install with:

```bash
npm install --save-dev fast-check
```

Each property test must run a **minimum of 100 iterations** (fast-check default is 100; set explicitly via `{ numRuns: 100 }`).

Each property test must be tagged with a comment in this format:
`// Feature: women-job-skill-app, Property <N>: <property_text>`

### Unit Tests (Jest + React Native Testing Library)

Specific examples to cover:

- App launches with Jobs tab active (Req 1.1)
- `JOB_LISTINGS` array has ≥ 6 items covering ≥ 2 categories (Req 7.1)
- `COURSE_LISTINGS` array has ≥ 4 items all in "Skill Courses" (Req 7.2)
- `CategoryFilter` for jobs renders exactly `["All", "IT Jobs", "Part-time Jobs", "Remote Jobs"]` (Req 3.1)
- `CategoryFilter` for courses renders exactly `["All", "Skill Courses"]` (Req 3.2)
- `JobsScreen` renders a `SearchBar` component (Req 4.1)
- `CoursesScreen` renders a `SearchBar` component (Req 4.2)
- Tab bar contains exactly two items labelled "Jobs" and "Courses" (Req 5.2)
- Tapping "Jobs" tab navigates to `JobsScreen` (Req 5.3)
- Tapping "Courses" tab navigates to `CoursesScreen` (Req 5.4)

### Property-Based Tests (fast-check)

```ts
// Feature: women-job-skill-app, Property 1: Card renders all required display fields
test('JobListing card contains all required fields', () => {
  fc.assert(fc.property(arbitraryJobListing(), (job) => {
    const { getByText } = render(<ListingCard item={job} type="job" />);
    expect(getByText(job.title)).toBeTruthy();
    expect(getByText(job.company)).toBeTruthy();
    expect(getByText(job.location)).toBeTruthy();
    expect(getByText(job.description)).toBeTruthy();
  }), { numRuns: 100 });
});

// Feature: women-job-skill-app, Property 2: Category filter returns only matching items
test('filterListings returns only items matching selected category', () => {
  fc.assert(fc.property(
    fc.array(arbitraryJobListing(), { minLength: 1 }),
    fc.constantFrom('All', 'IT Jobs', 'Part-time Jobs', 'Remote Jobs'),
    (jobs, category) => {
      const result = filterListings(jobs, category, '', j => [j.title, j.company, j.description]);
      if (category === 'All') {
        expect(result).toHaveLength(jobs.length);
      } else {
        result.forEach(j => expect(j.category).toBe(category));
      }
    }
  ), { numRuns: 100 });
});

// Feature: women-job-skill-app, Property 3: Search filter returns only items containing query
test('filterListings returns only items whose search fields contain the query', () => {
  fc.assert(fc.property(
    fc.array(arbitraryJobListing(), { minLength: 1 }),
    fc.string({ minLength: 1 }),
    (jobs, query) => {
      const result = filterListings(jobs, 'All', query, j => [j.title, j.company, j.description]);
      const q = query.toLowerCase();
      result.forEach(j => {
        const fields = [j.title, j.company, j.description].map(f => f.toLowerCase());
        expect(fields.some(f => f.includes(q))).toBe(true);
      });
    }
  ), { numRuns: 100 });
});

// Feature: women-job-skill-app, Property 4: Empty result set triggers "No results found"
test('EmptyState is shown when filtered list is empty', () => {
  fc.assert(fc.property(arbitraryJobListing(), (job) => {
    // Use a query guaranteed to match nothing
    const result = filterListings([job], 'All', '\x00\x01\x02', j => [j.title, j.company, j.description]);
    if (result.length === 0) {
      const { getByText } = render(<EmptyState />);
      expect(getByText('No results found')).toBeTruthy();
    }
  }), { numRuns: 100 });
});
```

Each correctness property in the design document is implemented by exactly one property-based test.
