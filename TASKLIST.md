# Task List

This file shows the current progress of all tasks in this project.
It is automatically updated by dev0 as tasks are completed.

---

## Phase 1

- [x] ✅ **Project Initialization & Configuration**
  Initialize a new Next.js project using App Router. Set up Tailwind CSS, ESLint, and Prettier. Create the basic folder structure for components, lib, and types. Initialize a git repository.

- [ ] ⏳ **Database Schema & Prisma Setup**
  Set up Prisma with SQLite. Define the schema with two main models: 'Video' (id, url, title, thumbnail, platform, createdAt) and 'Comment' (id, content, timestamp, videoId). Establish a one-to-many relationship between Video and Comment. Run the initial migration.

## Phase 2

- [ ] ⏳ **Video Metadata Extraction Service**
  Create a server-side utility function to parse YouTube/Vimeo URLs. Implement logic to fetch oEmbed data or scrape basic meta tags to retrieve the video title and thumbnail URL. Handle errors for invalid URLs.

- [ ] ⏳ **Add Video Server Action & UI**
  Create a Server Action to save a new video. It should use the utility from Task-3 to fetch metadata before saving to the DB. Create a UI component (Modal or Form) on the frontend to input a URL and submit.

- [ ] ⏳ **Video Library Grid View**
  Implement the main dashboard page displaying a grid of saved videos. Each card should show the thumbnail, title, and a 'Delete' button. Implement the read query to fetch videos from Prisma.

- [ ] ⏳ **Video Player Page & State**
  Create a dynamic route `/video/[id]`. Implement a video player component (using react-player or similar) that tracks the current playback time in a React state. Ensure the player loads the correct URL from the DB.

- [ ] ⏳ **Timestamped Comment Backend**
  Create Server Actions for adding and deleting comments. The 'Add' action must accept the video ID, text content, and the timestamp (in seconds).

- [ ] ⏳ **Comment Input & List UI**
  Build the sidebar/section next to the video player. It should list existing comments sorted by timestamp. Add an input form that, when submitted, captures the *current* player time from Task-6 state and sends it to the Server Action.

## Phase 3

- [ ] ⏳ **Click-to-Seek Implementation**
  Connect the comment list to the player. Clicking a timestamp on a comment should programmatically seek the video player to that specific second.

- [ ] ⏳ **Search and Filter**
  Add a search bar to the main library view to filter videos by title. Implement this using URL search params for shareability.

## Phase 4

- [ ] ⏳ **UI Polish & Responsive Design**
  Refine the styling. Ensure the video player and comment sidebar stack correctly on mobile devices. Add hover states, transitions, and loading skeletons.

## Phase 5

- [ ] ⏳ **Documentation & Cleanup**
  Finalize the README.md. Ensure all unused code is removed. Verify error handling for network failures (e.g., bad video URLs).

---

_Last updated by dev0 automation_
