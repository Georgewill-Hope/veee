# AI Productivity Workspace — Two-Week Build Plan

## Goal

Build a polished productivity dashboard where users can manage notes, tasks, and goals, turn notes into suggested actions, and view weekly progress. The product should feel intuitive, calm, responsive, and portfolio-ready.

## 14-day plan

### Day 1 — Product direction and UI foundation

- [✅] Confirm the v1 feature list and main user journey.
- [✅] Choose the visual style, colors, typography, and navigation structure.
- [✅] Create the application shell and shared design tokens.

### Day 2 — Reusable UI components

- [ ] Build buttons, inputs, selects, text areas, cards, badges, dialogs, tabs, and alerts.
- [ ] Add loading, empty, error, and success states.
- [ ] Check keyboard focus states and basic accessibility.

### Day 3 — Responsive dashboard layout

- [ ] Build the sidebar, mobile navigation, header, and main content area.
- [ ] Add routes or screen views for Overview, Notes, Tasks, and Goals.
- [ ] Test the layout on mobile, tablet, and desktop sizes.

### Day 4 — Overview screen

- [ ] Design the dashboard summary cards and weekly progress area.
- [ ] Add realistic mock data for completed tasks, active goals, and recent notes.
- [ ] Create a clear first-use empty state.

### Day 5 — Notes UI

- [ ] Build the notes list, search field, filters, and note cards.
- [ ] Build the create/edit note form.
- [ ] Add note details and delete confirmation interactions.

### Day 6 — Tasks UI

- [ ] Build the task list, task cards, completion controls, and task form.
- [ ] Add priority, due date, category, and status display.
- [ ] Add filter and sort controls using mock data.

### Day 7 — Goals UI

- [ ] Build goal cards, progress indicators, target dates, and status labels.
- [ ] Build the create/edit goal form.
- [ ] Decide and document how goal progress will be calculated.

### Day 8 — Note-to-actions interaction

- [ ] Add a “Turn into actions” action to the note interface.
- [ ] Create the suggested-actions review screen or dialog.
- [ ] Allow users to edit, accept, reject, and bulk-create suggestions using local mock state.

### Day 9 — UI polish and interaction quality

- [ ] Connect the screens with realistic local state and navigation.
- [ ] Refine spacing, typography, icons, button feedback, and micro-interactions.
- [ ] Add responsive and accessible behavior across all screens.

### Day 10 — Frontend validation

- [ ] Add client-side form validation and useful error messages.
- [ ] Test empty, loading, completed, overdue, and invalid form states.
- [ ] Remove unused starter code and fix visible UI or TypeScript issues.

### Day 11 — Supabase setup

- [ ] Create the Supabase project and configure environment variables.
- [ ] Install and configure the Supabase JavaScript client.
- [ ] Create the database schema for profiles, notes, tasks, and goals.

### Day 12 — Authentication and database security

- [ ] Add sign up, sign in, sign out, session persistence, and protected routes.
- [ ] Connect the application to the authenticated user.
- [ ] Enable Row Level Security and add ownership policies for every user-owned table.

### Day 13 — Replace mock data with Supabase data

- [ ] Connect notes, tasks, and goals to Supabase CRUD operations.
- [ ] Connect task filters and weekly progress to real user data.
- [ ] Add database loading, error, retry, and empty states.
- [ ] Verify that users cannot access another user’s records.

### Day 14 — Testing, and deployment

- [ ] Run TypeScript checks, linting, production build, and manual end-to-end testing.
- [ ] Verify authentication redirects, RLS policies, responsive layouts, and core workflows.
- [ ] Deploy the application and confirm production environment variables.
- [ ] Update the README with setup instructions, features, architecture, and screenshots.

## Definition of done

- [ ] The dashboard is responsive, accessible, and visually consistent.
- [ ] Users can authenticate and manage their own notes, tasks, and goals.
- [ ] Tasks can be filtered and completed.
- [ ] Notes can produce editable suggested actions.
- [ ] The overview shows a weekly progress snapshot from the user’s data.
- [ ] Supabase RLS protects every user-owned record.
- [ ] The application builds, deploys, and is documented for portfolio review.

## Post-v1 ideas

- [ ] Add a real AI provider for improved note-to-action suggestions.
- [ ] Add reminders, recurring tasks, calendar integration, and collaboration.
- [ ] Add richer note editing and file attachments.
