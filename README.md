[README.md](https://github.com/user-attachments/files/26070480/README.md)
[README.md](https://github.com/user-attachments/files/26070480/README.md)
<div align="center">

# 📚 Book Haven

**A reading community powered by Claude AI**

[Live Demo](#) · [Report Bug](#) · [Request Feature](#)

![Next.js](https://img.shields.io/badge/Next.js_14-black?style=flat&logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
![Claude AI](https://img.shields.io/badge/Claude_AI-D97757?style=flat)
![Vercel](https://img.shields.io/badge/Vercel-black?style=flat&logo=vercel&logoColor=white)

</div>

---

Book Haven is a full-stack reading community where users track books, write reviews, join reading groups, and get an AI companion that knows their library inside out. Built with Next.js 14, Supabase, and the Anthropic Claude API.

![Book Haven Dashboard](https://via.placeholder.com/1200x600/1a1a2e/ffffff?text=Book+Haven+Dashboard)

---

## Features

- **Personal Library** — Track books across three shelves: currently reading, read, and want to read. Log your current page and see your progress.
- **Book Search** — Search 40 million titles via the Google Books API with real covers, metadata, and one-click shelf adding.
- **Reviews & Discussions** — Write reviews with star ratings, start discussion threads per book, reply to other readers.
- **Reading Groups** — Create and join public or private reading groups, set a group book, and discuss together.
- **✦ AI Reading Companion** — Chat with Claude about your current book. Spoiler guard activates automatically based on your page number.
- **✦ AI Book Summaries** — Spoiler-free overviews or full literary analysis for any book, cached for fast repeat access.
- **✦ AI Discussion Questions** — Generate thoughtful discussion prompts for any book with one click.
- **✦ AI Review Assistant** — Answer three guided questions and get a polished review drafted for you.
- **✦ AI Book Recommendations** — Natural language search: ask Claude for books matching any description.
- **✦ Reading Personality** — Claude analyzes your full library and generates a personalized reader profile with recommendations.
- **Google Sign-In** — One-click authentication via Google OAuth, powered by Supabase Auth.
- **Settings** — Update profile, change email/password, configure AI tone and spoiler preferences.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Database & Auth | Supabase (PostgreSQL + Row Level Security) |
| AI | Anthropic Claude API (Sonnet + Opus) |
| Book Data | Google Books API |
| Hosting | Vercel |
| Fonts | Fraunces · DM Sans (UI) · Times New Roman (editorial) |

---

## Project Structure

```
src/
├── app/
│   ├── page.tsx                         # Home — landing or feed depending on auth
│   ├── login/                           # Sign in
│   ├── signup/                          # Create account
│   ├── search/                          # Book search + AI recommendations
│   ├── book/[id]/                       # Book detail, reviews, discussions, AI summary
│   ├── library/                         # Personal shelves + reading progress
│   ├── companion/                       # AI reading companion (streaming chat)
│   ├── groups/                          # Reading groups list
│   ├── groups/[id]/                     # Group detail page
│   ├── groups/new/                      # Create a group
│   ├── discussions/[id]/                # Discussion thread + replies
│   ├── discussions/new/                 # Start a discussion
│   ├── settings/                        # Profile, account, AI preferences
│   ├── profile/[username]/              # Public profile + AI reading insights
│   └── api/ai/
│       ├── companion/route.ts           # Streaming AI chat
│       ├── summary/route.ts             # Book summary (cached 90 days)
│       ├── discussion-questions/        # AI discussion Qs (cached)
│       ├── review-draft/                # AI review assistant
│       ├── insights/route.ts            # Reading personality (Opus)
│       └── search/route.ts              # Natural language book search
├── components/
│   ├── Navbar.tsx
│   ├── Sidebar.tsx
│   ├── AppLayout.tsx
│   ├── BookCard.tsx
│   └── StarRating.tsx
└── lib/
    ├── supabase/client.ts
    ├── supabase/server.ts
    ├── supabase/middleware.ts
    ├── googleBooks.ts
    └── types.ts
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- A [Supabase](https://supabase.com) project
- An [Anthropic](https://console.anthropic.com) API key
- A [Google Cloud](https://console.cloud.google.com) project (for OAuth + Books API)

### 1. Clone the repo

```bash
git clone https://github.com/solutionscorbo-sudo/Bookhaven.git
cd Bookhaven
npm install
```

### 2. Set up environment variables

Copy the example file and fill in your keys:

```bash
cp .env.local.example .env.local
```

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGci...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGci...
ANTHROPIC_API_KEY=sk-ant-...
NEXT_PUBLIC_GOOGLE_BOOKS_API_KEY=AIzaSy...
```

### 3. Set up the database

Open your Supabase project → **SQL Editor** → paste the entire contents of `supabase/schema.sql` → click **Run**.

This creates all 15 tables with Row Level Security policies.

### 4. Set up Google OAuth

1. Go to [Google Cloud Console](https://console.cloud.google.com) → your project
2. **APIs & Services → OAuth consent screen** → fill in app name and email
3. **Credentials → + Create Credentials → OAuth client ID**
   - Application type: Web application
   - Authorized Redirect URI: `https://YOUR-PROJECT-ID.supabase.co/auth/v1/callback`
4. Copy the Client ID and Client Secret
5. In Supabase → **Authentication → Providers → Google** → toggle ON → paste both values → Save

### 5. Enable Google Books API

1. Go to `console.cloud.google.com/apis/library/books.googleapis.com` → **Enable**
2. **Credentials → + Create Credentials → API key** → copy the key
3. Add as `NEXT_PUBLIC_GOOGLE_BOOKS_API_KEY` in your `.env.local`

### 6. Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

---

## Deploying to Vercel

```bash
npm install -g vercel
vercel
```

Or connect your GitHub repo to Vercel for automatic deployments on every push. Add all five environment variables in **Vercel → Settings → Environment Variables**, then redeploy.

---

## Database Schema

15 tables with full Row Level Security:

| Table | Description |
|---|---|
| `profiles` | User profiles (extends Supabase auth) |
| `books` | Book catalog populated from Google Books |
| `user_books` | User shelves (reading / read / want_to_read) |
| `reviews` | Reviews with ratings |
| `discussions` | Discussion threads per book |
| `discussion_replies` | Replies to threads |
| `groups` | Reading groups |
| `group_members` | Group membership and roles |
| `group_books` | Books assigned to groups |
| `book_ai_content` | Cached AI summaries and discussion questions |
| `reading_companion_messages` | Per-user per-book AI chat history |
| `user_ai_profiles` | Cached AI reading personality profiles |
| `likes` | Likes on reviews, discussions, replies |
| `follows` | User follows |
| `notifications` | Likes, replies, follows, group invites |

---

## AI Features

All AI features use the Anthropic Claude API. The companion and summary endpoints call `claude-sonnet-4-6`; the reading personality endpoint uses `claude-opus-4-6` for higher quality output.

| Feature | Model | Caching |
|---|---|---|
| Reading Companion | claude-sonnet-4-6 | None (conversational) |
| Book Summary | claude-sonnet-4-6 | 90 days in Supabase |
| Discussion Questions | claude-sonnet-4-6 | 90 days in Supabase |
| Review Draft | claude-sonnet-4-6 | None |
| Natural Language Search | claude-sonnet-4-6 | None |
| Reading Personality | claude-opus-4-6 | 30 days in Supabase |

---

## Roadmap

- [ ] Notifications page
- [ ] Other user profile pages (view, follow, unfollow)
- [ ] Like buttons wired to database
- [ ] Reading progress update UI
- [ ] Search for users and groups
- [ ] Forgot password flow
- [ ] Mobile bottom navigation bar
- [ ] Reading Groups — group chat and Claude-facilitated summaries
- [ ] Author pages
- [ ] Curated reading lists with AI descriptions

---

## Contributing

Pull requests are welcome. For major changes, open an issue first to discuss what you'd like to change.

```bash
# Create a feature branch
git checkout -b feature/your-feature-name

# Make your changes, then
git commit -m "add: your feature description"
git push origin feature/your-feature-name
```

---

## License

MIT — see [LICENSE](LICENSE) for details.

---

<div align="center">

Built with ♥ using [Next.js](https://nextjs.org), [Supabase](https://supabase.com), and [Claude AI](https://anthropic.com)

</div>
