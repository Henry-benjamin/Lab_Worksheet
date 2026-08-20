# Software Engineering Essentials — Lab Worksheet

## Part A: Problem Identification and Team Setup

### Problem Statement

Students and self-taught software developers frequently struggle to manage learning milestones and project assignments across multiple disjointed web platforms. This occurs daily during coursework, leading to missed submission deadlines, fragmented study schedules, and increased academic stress. Without a centralized tracking tool, students waste valuable time manually cross-referencing tasks, resulting in incomplete projects and lower overall learning outcomes.

### Team Roles

- **Henry Benjamin:** Product Owner (Manages user stories, sprint backlog, and prioritization logic)
- **Byaombe wilondja:** Presenter (Leads project pitch structure, slide flow, and verbal presentation)
- **Fredi basengelele:** Designer (Focuses on application workflow, board design, and visual assets)
- **Bisheni benjamin:** Researcher (Gathers user requirements, competitor analysis, and acceptance criteria)

## Part B: Sprint Planning on GitHub Projects / Board Setup

### Board Column Structure

Set up your board columns in this exact order:

1. Backlog
2. Sprint 1 - In Progress
3. In Review
4. Done

### User Stories & Acceptance Criteria

#### Items in "Sprint 1 - In Progress" Column

- **Story 1: User Account Authentication**
  - **Card Text:** As a student, I want to create an account and log in so that my personal learning data and progress are saved securely.
  - **Acceptance Criterion:** The system allows registration and login with input validation, displaying an error message for invalid credentials.
  - **Assignee:** Henry Benjamin (Product Owner)

- **Story 2: Core Task Creation**
  - **Card Text:** As a student, I want to create new task cards with titles and due dates so that I can capture incoming coursework immediately.
  - **Acceptance Criterion:** New tasks appear on the user dashboard immediately upon submission with all populated fields intact.
  - **Assignee:** Bisheni benjamin (Researcher)

- **Story 3: Task Status Toggle**
  - **Card Text:** As a student, I want to update task statuses to "In Progress" or "Completed" so that I can track active daily progress.
  - **Acceptance Criterion:** Changing a task status updates its visual badge state and saves changes persistently in the user profile.
  - **Assignee:** Byaombe wilondja (Designer)

- **Story 4: Dashboard Overview**
  - **Card Text:** As a student, I want to view a centralized dashboard of pending tasks so that I can plan my study priorities for the day.
  - **Acceptance Criterion:** Dashboard renders all active tasks sorted chronologically by upcoming target completion dates.
  - **Assignee:** fredi basengelele (Presenter)

#### Items in "Backlog" Column

- **Story 5: Automated Deadline Notifications**
  - **Card Text:** As a student, I want to receive browser notifications for tasks due within 24 hours so that I avoid missing deadlines.
  - **Acceptance Criterion:** System triggers a push notification banner when a task due date is under 24 hours away.

- **Story 6: Visual Progress Analytics**
  - **Card Text:** As a student, I want to view a completion progress bar so that I can stay motivated throughout my study sprint.
  - **Acceptance Criterion:** A dynamic chart automatically reflects the percentage of finished versus pending tasks.

- **Story 7: Subject Tagging & Filtering**
  - **Card Text:** As a student, I want to categorize tasks by subject tags so that I can filter my workload during specific study sessions.
  - **Acceptance Criterion:** Selecting a course tag filters the active list view to display only matching tasks.

- **Story 8: System Theme Toggle**
  - **Card Text:** As a student, I want to switch to dark mode so that I can use the application comfortably during night study hours.
  - **Acceptance Criterion:** Clicking the theme toggle switches background and text styling variables instantly across all screens.

### Worksheet Prioritization Explanation

We selected User Account Authentication, Core Task Creation, Task Status Toggle, and Dashboard Overview for Sprint 1 because they establish the foundational Minimum Viable Product (MVP). Without user accounts, personal study data cannot persist; without creation, status updates, and dashboard visibility, the core problem of task tracking remains unsolved. Secondary features like automated notifications, visual analytics, subject filtering, and dark mode add value but depend entirely on having a functional task data layer first. Prioritizing core functionality in Sprint 1 guarantees a testable, baseline application.
EOF
