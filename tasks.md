# Implementation Plan: Women Job & Skill Opportunities App

## Overview

Implement a React Native (Expo) mobile app with TypeScript that displays job listings and skill courses using static data, category filtering, keyword search, and a persistent bottom tab navigator.

## Tasks

- [x] 1. Initialise project and define data models
  - Scaffold a new Expo project with TypeScript template (`npx create-expo-app women-job-skill-app --template expo-template-blank-typescript`)
  - Install Expo Router and React Native Testing Library (`npx expo install expo-router react-native-safe-area-context react-native-screens`)
  - Install testing dependencies (`npm install --save-dev fast-check @testing-library/react-native @testing-library/jest-native`)
  - Create `types/index.ts` and define `JobListing` and `CourseListing` interfaces as specified in the design
  - _Requirements: 1.2, 2.1, 7.4_

- [ ] 2. Create static data module
  - [x] 2.1 Implement `data/staticData.ts` with `JOB_LISTINGS` (≥ 6 records, ≥ 2 categories) and `COURSE_LISTINGS` (≥ 4 records, all "Skill Courses")
    - Cover categories: "IT Jobs", "Part-time Jobs", "Remote Jobs"
    - All records inline — no file I/O or network calls
    - _Requirements: 7.1, 7.2, 7.3, 7.4_

  - [ ]* 2.2 Write unit tests for static data shape
    - Assert `JOB_LISTINGS.length >= 6` and covers ≥ 2 distinct categories
    - Assert `COURSE_LISTINGS.length >= 4` and all items have `category === 'Skill Courses'`
    - _Requirements: 7.1, 7.2_

- [ ] 3. Implement shared filtering logic
  - [x] 3.1 Create `utils/filterListings.ts` exporting the generic `filterListings<T>` pure function as defined in the design
    - Handles "All" category pass-through, case-insensitive `String.includes` search, combined category + search filtering
    - _Requirements: 3.3, 3.4, 3.5, 4.3, 4.4, 4.5_

  - [ ]* 3.2 Write property test for Property 2: Category filter returns only matching items
    - **Property 2: Category filter returns only matching items**
    - **Validates: Requirements 3.3, 3.4, 3.5**
    - Use `fc.array(arbitraryJobListing())` and `fc.constantFrom('All', 'IT Jobs', 'Part-time Jobs', 'Remote Jobs')`, `numRuns: 100`

  - [ ]* 3.3 Write property test for Property 3: Search filter returns only items containing the query
    - **Property 3: Search filter returns only items containing the query (case-insensitive)**
    - **Validates: Requirements 4.3, 4.4, 4.5**
    - Use `fc.array(arbitraryJobListing())` and `fc.string({ minLength: 1 })`, `numRuns: 100`

- [ ] 4. Build shared UI components
  - [x] 4.1 Implement `components/SearchBar.tsx` matching the `SearchBarProps` interface
    - Renders a `TextInput` with placeholder support; calls `onChangeText` on every keystroke
    - _Requirements: 4.1, 4.2_

  - [x] 4.2 Implement `components/CategoryFilter.tsx` matching the `CategoryFilterProps` interface
    - Renders a horizontal scrollable row of pressable category chips; highlights the selected chip
    - _Requirements: 3.1, 3.2, 3.6_

  - [x] 4.3 Implement `components/ListingCard.tsx` matching the `ListingCardProps` interface
    - For `type === 'job'`: display title, company, location, description
    - For `type === 'course'`: display name, duration, description
    - _Requirements: 1.2, 2.1, 6.2_

  - [x] 4.4 Implement `components/EmptyState.tsx` matching the `EmptyStateProps` interface
    - Renders "No results found" message (or custom `message` prop) centred on screen
    - _Requirements: 4.6_

  - [ ]* 4.5 Write property test for Property 1: Card renders all required display fields
    - **Property 1: Card renders all required display fields**
    - **Validates: Requirements 1.2, 2.1**
    - Use `arbitraryJobListing()` and `arbitraryCourseListing()` arbitraries, `numRuns: 100`

  - [ ]* 4.6 Write property test for Property 4: Empty result set triggers "No results found"
    - **Property 4: Empty result set triggers "No results found" message**
    - **Validates: Requirements 4.6**
    - Use `arbitraryJobListing()` with a query guaranteed to match nothing (e.g. `'\x00\x01\x02'`), `numRuns: 100`

- [x] 5. Checkpoint — Ensure all tests pass
  - Run `npx jest --runInBand` and confirm all unit and property tests pass. Ask the user if any questions arise.

- [ ] 6. Set up Expo Router tab navigation
  - [x] 6.1 Create `app/(tabs)/_layout.tsx` with a `Tabs` navigator containing two tabs: "Jobs" and "Courses"
    - Use Expo Router `<Tabs>` component; active tab highlighted automatically
    - _Requirements: 5.1, 5.2, 5.5_

  - [ ]* 6.2 Write unit tests for navigation
    - Assert tab bar renders exactly two items labelled "Jobs" and "Courses"
    - Assert tapping "Jobs" navigates to `JobsScreen` and tapping "Courses" navigates to `CoursesScreen`
    - _Requirements: 5.2, 5.3, 5.4_

- [ ] 7. Implement Jobs screen
  - [x] 7.1 Create `app/(tabs)/index.tsx` (JobsScreen)
    - Import `JOB_LISTINGS` from static data
    - Manage `searchQuery` and `selectedCategory` with `useState`
    - Derive `filteredJobs` with `useMemo` using `filterListings`
    - Render `SearchBar`, `CategoryFilter` with `["All", "IT Jobs", "Part-time Jobs", "Remote Jobs"]`, `FlatList` of job `ListingCard`s, and `EmptyState` when list is empty
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 3.1, 3.3, 3.5, 3.6, 4.1, 4.3, 4.5, 4.6_

  - [ ]* 7.2 Write unit tests for JobsScreen
    - Assert Jobs tab is active on launch (default screen)
    - Assert `SearchBar` is rendered
    - Assert `CategoryFilter` renders exactly `["All", "IT Jobs", "Part-time Jobs", "Remote Jobs"]`
    - _Requirements: 1.1, 3.1, 4.1_

- [ ] 8. Implement Courses screen
  - [x] 8.1 Create `app/(tabs)/courses.tsx` (CoursesScreen)
    - Import `COURSE_LISTINGS` from static data
    - Manage `searchQuery` and `selectedCategory` with `useState`
    - Derive `filteredCourses` with `useMemo` using `filterListings`
    - Render `SearchBar`, `CategoryFilter` with `["All", "Skill Courses"]`, `FlatList` of course `ListingCard`s, and `EmptyState` when list is empty
    - _Requirements: 2.1, 2.2, 2.3, 3.2, 3.4, 3.5, 3.6, 4.2, 4.4, 4.5, 4.6_

  - [ ]* 8.2 Write unit tests for CoursesScreen
    - Assert `SearchBar` is rendered
    - Assert `CategoryFilter` renders exactly `["All", "Skill Courses"]`
    - _Requirements: 3.2, 4.2_

- [x] 9. Apply global styles and responsive layout
  - Create `constants/theme.ts` with shared colour palette, font sizes, and spacing values
  - Apply consistent card spacing, typography, and colour contrast across all components
  - Ensure layouts use `flex` and percentage-based sizing for mobile responsiveness
  - _Requirements: 6.1, 6.2, 6.3, 6.4_

- [x] 10. Final checkpoint — Ensure all tests pass
  - Run `npx jest --runInBand` and confirm all tests pass. Verify the app runs in Expo Go / web preview (`npx expo start --web`). Ask the user if any questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Each task references specific requirements for traceability
- Property tests use `fast-check` with `numRuns: 100` and must include the comment tag `// Feature: women-job-skill-app, Property <N>: <property_text>`
- The app must run fully in Expo Go / web preview — no Android Studio, physical device, or network connectivity required
