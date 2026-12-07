# ember

a quiet place to notice when you're taking care of yourself.

## what is ember?

ember is a mental health tracking app that celebrates small acts of self-care without judgment. most health apps make you feel bad if you break a streak or miss a day. ember doesn't. it just quietly acknowledges that you showed up for yourself, in whatever way that looked like.

log activities like exercise, meditation, cleaning your room, or calling a friend. watch your counter grow showing "times you chose yourself." see which days you showed up on a calendar. get daily affirmations that actually feel honest.

it's built on the ember metaphor: a small flame that never fully goes out, even in dark times.

## features

- **activity logging** — add what you did for self-care in seconds
- **categories** — organize by movement, self care, home, social, or other
- **counter** — a quiet tally of how often you've spent time for yourself. it's not a streak to protect or a goal to hit, just a way to see how much time you give yourself
- **calendar view** — visual reminder of which days you showed up
- **category filtering** — focus on one type of activity at a time
- **daily affirmations** — unique, honest reminders each day (powered by Claude API)
- **responsive design** — works great on mobile
- **warm, minimal aesthetic** — lowercase branding, no guilt

## tech stack

- **frontend** — React + Next.js
- **styling** — Styled Components
- **database** — MongoDB + Mongoose
- **data fetching** — useSWR
- **notifications** — react-hot-toast
- **ai affirmations** — Claude API
- **auth** — NextAuth.js (in progress)

## project structure

```
ember/
├── pages/
│   ├── api/
│   │   ├── entries/          # CRUD operations for activities
│   │   ├── counter.js        # Counter endpoint (total entries)
│   │   ├── affirmation.js    # Daily affirmations
│   │   └── auth/             # NextAuth routes
│   ├── index.js              # Main homepage
│   └── auth/signin.js        # Login page (in progress)
├── components/
│   ├── ActivityList/         # List of logged activities
│   ├── ActivityListItem/     # Individual activity card
│   ├── Calendar/             # Calendar view with activity dots
│   ├── FilterButtons/        # Category filtering
│   ├── BottomSheet/          # Edit/delete options
│   ├── Form/                 # Add/edit activity form
│   ├── Button/               # Reusable button component
│   ├── EntryCounter/         # "times you chose yourself" counter
│   ├── AffirmationDisplay/   # Daily affirmation text
│   ├── SplashScreen/         # Affirmation splash on load
│   └── ViewToggle/           # List/calendar toggle
├── hooks/
│   └── useAffirmation.js     # Fetch and cache daily affirmations
├── lib/
│   ├── calendarHelpers.js    # Calendar utility functions
│   └── affirmations.json     # Pre-generated affirmation library
├── db/
│   ├── models/
│   │   └── Entry.js          # MongoDB Entry schema
│   └── connect.js            # MongoDB connection
└── public/
    └── affirmations.json     # Affirmation data for local fetching
```

## getting started

### prerequisites

- Node.js 16+
- MongoDB Atlas account (free tier works)
- Claude API key (for affirmations)

### installation

1. Clone the repo

```bash
git clone https://github.com/SimonNancekievill/ember.git
cd ember
```

2. Install dependencies

```bash
npm install
```

3. Set up environment variables
   Create a `.env.local` file:

```
MONGODB_URI=your_mongodb_connection_string
CLAUDE_API_KEY=your_claude_api_key
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=generate_a_random_string
GITHUB_ID=your_github_oauth_id
GITHUB_SECRET=your_github_oauth_secret
```

4. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### test credentials

to try the app without setting up GitHub OAuth, sign in with the built-in test account:

- **username:** `fisch`
- **password:** `fisch`

this account is for local development and demos only.

## database schema

**Entry Model**

```javascript
{
  name: String,           // Activity name (e.g., "went for a walk")
  category: String,       // movement, self care, home, social, other
  createdAt: Date,        // When the activity was logged
  updatedAt: Date,
  userId: String          // User ID from NextAuth (coming soon)
}
```

## api endpoints

### GET `/api/entries`

Fetch all activities for the logged-in user.

### POST `/api/entries`

Create a new activity.

```json
{
  "name": "went for a walk",
  "category": "movement"
}
```

### PUT `/api/entries/[id]`

Update an activity.

### DELETE `/api/entries/[id]`

Delete an activity.

### GET `/api/counter`

Get total count of activities logged.

### GET `/api/affirmation`

Get today's affirmation (cached in localStorage).

## color palette

- **movement** — #E0A560 (warm gold)
- **self care** — #2B9B7E (teal)
- **home** — #7BA3D1 (soft blue)
- **social** — #D97B88 (warm mauve)
- **other** — #B8A899 (neutral taupe)
- **primary text** — #1C1C1C
- **background** — #F7F5F2

## how to contribute

found a bug? have a feature idea? feel free to open an issue or submit a pull request.

## philosophy

ember is built on a few core ideas:

1. **no judgment** — missing a day doesn't reset anything or make you feel bad. the counter is there to show you how often you spend time for yourself, never to pressure you
2. **small wins count** — logging a shower is as valid as running a marathon
3. **honest, not toxic** — affirmations feel real, not motivational-poster generic
4. **friction-free** — logging takes seconds, not minutes
5. **quiet** — no push notifications, no guilt mechanics, just a gentle reminder that you're here

## license

MIT License. See LICENSE file for details.

---

built during bootcamp as a capstone project. if you're building something for mental health, make it honest.
