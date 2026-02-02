# FrameKeeper

> Your personal video library with timestamped insights.

FrameKeeper is a full-stack bookmarking tool designed for video content. Unlike standard bookmark managers, FrameKeeper understands that the value of a video often lies in specific moments. It allows you to save videos from YouTube and Vimeo, automatically extracting metadata, and enables you to attach notes to specific timestamps. Click a note, and the video jumps right to that moment.

## Tech Stack

- **Framework:** Next.js 14+ (App Router)
- **Language:** TypeScript
- **Database:** SQLite (via Prisma ORM)
- **Styling:** Tailwind CSS
- **Video Handling:** React Player / oEmbed

## Features

- **Smart Bookmarking:** Paste a URL, and FrameKeeper fetches the title and thumbnail automatically.
- **Timestamped Notes:** Add comments while watching; the app captures the exact second.
- **Instant Seek:** Click any saved comment to jump the video player to that context.
- **Library Management:** Search, filter, and manage your video collection in a clean grid layout.

## Getting Started

1. **Clone the repository**
   ```bash
   git clone <repo-url>
   cd framekeeper
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Setup Database**
   ```bash
   npx prisma generate
   npx prisma db push
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Open the app**
   Visit `http://localhost:3000` in your browser.

## Documentation

- See [TASKLIST.md](TASKLIST.md) for the development roadmap.
- See [.dev0/RULES.md](.dev0/RULES.md) for coding standards.
