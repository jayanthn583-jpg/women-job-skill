# Requirements Document

## Introduction

The Women Job & Skill Opportunities App is a mobile-friendly application that helps women discover job opportunities and skill development courses. The app presents static sample data in a clean card-based layout, supports category filtering, and provides a search bar to quickly find relevant jobs or courses. No device hardware features (GPS, SMS, camera) are required, and the app runs fully in preview mode without Android Studio.

## Glossary

- **App**: The Women Job & Skill Opportunities mobile application
- **Job_Listing**: A single job opportunity record containing a title, company name, location, and short description
- **Course_Listing**: A single skill development course record containing a name, duration, and description
- **Category**: A label used to group Job_Listings or Course_Listings (e.g., IT Jobs, Part-time Jobs, Remote Jobs, Skill Courses)
- **Search_Bar**: A text input component that filters visible Job_Listings or Course_Listings by matching the query against relevant fields
- **Jobs_Screen**: The screen that displays Job_Listings
- **Courses_Screen**: The screen that displays Course_Listings
- **Navigation_Bar**: The bottom navigation component that allows switching between Jobs_Screen and Courses_Screen
- **Card**: A visual UI component that displays a single Job_Listing or Course_Listing
- **Static_Data**: Hardcoded sample records bundled with the App at build time

---

## Requirements

### Requirement 1: Display Job Listings on Home Screen

**User Story:** As a woman job seeker, I want to see a list of job opportunities on the home screen, so that I can quickly browse available positions.

#### Acceptance Criteria

1. THE App SHALL display the Jobs_Screen as the default screen on launch.
2. THE Jobs_Screen SHALL render each Job_Listing as a Card containing the job title, company name, location, and short description.
3. THE App SHALL load Job_Listings from Static_Data at startup.
4. WHEN the Jobs_Screen contains more Job_Listings than fit on one screen, THE Jobs_Screen SHALL allow vertical scrolling to reveal all Job_Listings.

---

### Requirement 2: Display Skill Development Courses

**User Story:** As a woman learner, I want to browse skill development courses, so that I can find opportunities to grow my professional skills.

#### Acceptance Criteria

1. THE Courses_Screen SHALL render each Course_Listing as a Card containing the course name, duration, and description.
2. THE App SHALL load Course_Listings from Static_Data at startup.
3. WHEN the Courses_Screen contains more Course_Listings than fit on one screen, THE Courses_Screen SHALL allow vertical scrolling to reveal all Course_Listings.

---

### Requirement 3: Category Filtering

**User Story:** As a user, I want to filter jobs and courses by category, so that I can focus on the type of opportunity most relevant to me.

#### Acceptance Criteria

1. THE Jobs_Screen SHALL display the following selectable categories: "All", "IT Jobs", "Part-time Jobs", and "Remote Jobs".
2. THE Courses_Screen SHALL display the following selectable categories: "All" and "Skill Courses".
3. WHEN a user selects a category on the Jobs_Screen, THE Jobs_Screen SHALL display only Job_Listings that belong to the selected category.
4. WHEN a user selects a category on the Courses_Screen, THE Courses_Screen SHALL display only Course_Listings that belong to the selected category.
5. WHEN a user selects the "All" category, THE App SHALL display all Job_Listings or Course_Listings for the active screen without filtering.
6. THE App SHALL highlight the currently selected category to indicate the active filter.

---

### Requirement 4: Search

**User Story:** As a user, I want to search for jobs or courses by keyword, so that I can quickly find specific opportunities without scrolling through all items.

#### Acceptance Criteria

1. THE Jobs_Screen SHALL display a Search_Bar at the top of the screen.
2. THE Courses_Screen SHALL display a Search_Bar at the top of the screen.
3. WHEN a user types a query into the Search_Bar on the Jobs_Screen, THE Jobs_Screen SHALL display only Job_Listings whose title, company name, or description contains the query string (case-insensitive match).
4. WHEN a user types a query into the Search_Bar on the Courses_Screen, THE Courses_Screen SHALL display only Course_Listings whose name or description contains the query string (case-insensitive match).
5. WHEN the Search_Bar is empty, THE App SHALL display all items for the active screen subject to the active category filter.
6. IF a search query matches no Job_Listings or Course_Listings, THEN THE App SHALL display a "No results found" message in place of the item list.

---

### Requirement 5: Navigation Between Screens

**User Story:** As a user, I want to switch between the Jobs and Courses screens, so that I can access both types of opportunities from a single app.

#### Acceptance Criteria

1. THE App SHALL display a Navigation_Bar persistently at the bottom of every screen.
2. THE Navigation_Bar SHALL contain two navigation items: "Jobs" and "Courses".
3. WHEN a user taps "Jobs" in the Navigation_Bar, THE App SHALL navigate to the Jobs_Screen.
4. WHEN a user taps "Courses" in the Navigation_Bar, THE App SHALL navigate to the Courses_Screen.
5. THE Navigation_Bar SHALL visually indicate the currently active screen.

---

### Requirement 6: UI Design and Layout

**User Story:** As a user, I want a clean, mobile-friendly interface, so that the app is easy and pleasant to use on a smartphone.

#### Acceptance Criteria

1. THE App SHALL render all screens using a responsive layout optimised for mobile screen sizes.
2. THE App SHALL display Job_Listings and Course_Listings using a Card layout with consistent spacing and typography.
3. THE App SHALL use a colour scheme and font sizes that ensure readable text contrast on mobile displays.
4. THE App SHALL NOT require any device hardware features including GPS, SMS, or camera.

---

### Requirement 7: Static Sample Data

**User Story:** As a developer, I want the app to use static sample data, so that the app can run in preview mode without a backend or device-specific services.

#### Acceptance Criteria

1. THE Static_Data SHALL include a minimum of 6 Job_Listings covering at least two of the following categories: IT Jobs, Part-time Jobs, Remote Jobs.
2. THE Static_Data SHALL include a minimum of 4 Course_Listings in the Skill Courses category.
3. THE App SHALL function fully in preview mode without requiring Android Studio, a physical device, or network connectivity.
4. THE Static_Data SHALL be defined within the application source so that no external API calls are needed at runtime.
