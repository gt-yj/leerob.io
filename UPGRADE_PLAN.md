# Comprehensive Legacy Blog Audit & Update Plan: leerob.io

## Executive Summary

This Next.js 12 personal blog (built ~5 years ago) requires significant updates. The audit identified **29 page files**, **32 components**, **8 lib files**, **4 layouts**, and **7 config files**. Several services are broken, dependencies are outdated, and security issues need addressing.

**User Requirements:**
1. Replace Revue newsletter with **Buttondown**
2. Replace Twitter API with **react-tweet** (no API key needed)
3. Stay on **Pages Router** (not App Router)
4. **Remove Guestbook feature entirely** (and NextAuth)
5. Fix broken functionality first, then update dependencies

---

## PHASE 1: FIX BROKEN FUNCTIONALITY

### 1.1 Newsletter Migration (Revue → Buttondown)

**Files to Modify:**

| File | Changes Required |
|------|-----------------|
| `/pages/api/subscribe.ts` | Replace Revue API with Buttondown API |
| `/pages/api/subscribers.ts` | Replace Revue API with Buttondown API |
| `/components/Subscribe.tsx` | Update form submission (may work as-is) |
| `/components/metrics/Newsletter.tsx` | Update link from getrevue.co to buttondown.email |
| `/.env.example` | Replace `REVUE_API_KEY` with `BUTTONDOWN_API_KEY` |

**Buttondown API Implementation:**
```typescript
// Subscribe endpoint
const result = await fetch('https://api.buttondown.email/v1/subscribers', {
  method: 'POST',
  headers: {
    Authorization: `Token ${process.env.BUTTONDOWN_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({ email, tags: ['website'] })
});

// Subscribers count endpoint
const result = await fetch('https://api.buttondown.email/v1/subscribers', {
  headers: { Authorization: `Token ${process.env.BUTTONDOWN_API_KEY}` }
});
const data = await result.json();
const count = data.count; // Buttondown returns { count, results }
```

---

### 1.2 Twitter/Tweet Embedding (Twitter API → react-tweet)

**Solution:** Use `react-tweet` by Vercel - no API keys required, 35x less JavaScript than Twitter's widget.

**Files to Modify:**

| File | Changes Required |
|------|-----------------|
| `/components/Tweet.tsx` | Replace with react-tweet component |
| `/pages/tweets.tsx` | Remove `getTweets` call, use react-tweet directly |
| `/pages/blog/[slug].tsx` | Remove Twitter API integration |
| `/lib/twitter.ts` | **DELETE** - no longer needed |
| `/contentlayer.config.ts` | Remove `tweetIds` computed field (optional) |
| `/.env.example` | Remove `TWITTER_API_KEY` |
| `/package.json` | Add `react-tweet`, remove Twitter-related code |

**Implementation:**
```typescript
// components/Tweet.tsx - simplified
import { Tweet } from 'react-tweet';

export default function StaticTweet({ id }: { id: string }) {
  return <Tweet id={id} />;
}
```

**Pages to Update:**
- `/pages/tweets.tsx` - Has 23 hardcoded tweet IDs
- `/pages/blog/[slug].tsx` - Dynamically embeds tweets from blog posts

---

### 1.3 Remove Guestbook & Authentication (NextAuth)

**User Decision:** Remove guestbook feature entirely → No need for NextAuth.

**Files to DELETE (7):**
| File | Reason |
|------|--------|
| `/pages/guestbook.tsx` | Guestbook page |
| `/pages/api/guestbook/index.ts` | Guestbook API |
| `/pages/api/guestbook/[id].ts` | Guestbook API |
| `/pages/api/auth/[...nextauth].ts` | NextAuth API routes |
| `/components/Guestbook.tsx` | Guestbook component |
| `/components/SuccessMessage.tsx` | Only used by Guestbook |
| `/components/ErrorMessage.tsx` | Only used by Guestbook |

**Files to MODIFY (4):**
| File | Changes |
|------|---------|
| `/pages/_app.tsx` | Remove `SessionProvider` wrapper and `next-auth/react` import |
| `/components/Container.tsx` | Remove `<NavItem href="/guestbook" text="Guestbook" />` (line 78) |
| `/components/MobileMenu.tsx` | Remove Guestbook link (lines 60-67) |
| `/prisma/schema.prisma` | Remove `guestbook` model (keep `views` model) |

**Dependencies to REMOVE from package.json:**
- `next-auth` (4.0.5)

**Environment Variables to REMOVE:**
- `OAUTH_CLIENT_KEY`
- `OAUTH_CLIENT_SECRET`
- `NEXT_AUTH_SECRET` (was missing anyway)

---

## PHASE 2: DEPENDENCY UPDATES

### 2.1 Priority 1 - Critical Updates

| Package | Current | Target | Breaking Changes |
|---------|---------|--------|------------------|
| `next` | 12.0.7 | 14.x | Image component, middleware, config |
| `react` | 17.0.2 | 18.x | createRoot, Suspense, concurrent |
| `react-dom` | 17.0.2 | 18.x | Must match React version |
| `@types/react` | 17.0.37 | 18.x | Type updates |

**Next.js 12→14 Migration Steps:**
1. Update `next.config.js`:
   - Remove `swcMinify: true` (now default)
   - Change `images.domains` to `images.remotePatterns`
   - Remove Preact webpack alias (incompatible with React 18)
2. Update middleware file location if needed
3. Test all pages for hydration errors

### 2.2 Priority 2 - High Updates

| Package | Current | Target | Notes |
|---------|---------|--------|-------|
| `@prisma/client` | 3.6.0 | 5.x | Run `prisma generate` after |
| `prisma` | 3.6.0 | 5.x | Schema updates may be needed |
| `next-auth` | 4.0.5 | **REMOVE** | Guestbook removed, no auth needed |
| `swr` | 1.1.0 | 2.x | API changes (fetcher, options) |
| `typescript` | 4.5.2 | 5.x | Stricter types |
| `contentlayer` | 0.0.33 | — | **UNMAINTAINED** - see Phase 3 |

### 2.3 Priority 3 - Minor Updates

| Package | Current | Target |
|---------|---------|--------|
| `tailwindcss` | 3.0.0 | 3.4.x |
| `@tailwindcss/typography` | 0.5.0 | 0.5.x |
| `eslint` | 8.4.1 | 8.x |
| `eslint-config-next` | 12.0.7 | 14.x |
| `date-fns` | 2.27.0 | 3.x |
| `googleapis` | 48.0.0 | Latest |
| `motion` | 10.4.0 | Latest |
| `next-themes` | 0.0.15 | 0.3.x |

---

## PHASE 3: CONTENTLAYER REPLACEMENT (FUTURE)

**Issue:** Contentlayer is unmaintained and may break with Next.js 14+.

**Recommended Alternative:** Keep Contentlayer for now, but plan migration to:
- `velite` (Contentlayer spiritual successor)
- `next-mdx-remote` (simpler, well-maintained)

**Files affected if migrating:**
- `/contentlayer.config.ts` - Replace entirely
- All files importing from `.contentlayer/generated`
- `/next.config.js` - Remove `withContentlayer` wrapper

**Recommendation:** Test Contentlayer with Next.js 14 first. Only migrate if it breaks.

---

## COMPLETE FILE INVENTORY

### Files to CREATE (1)
| File | Purpose |
|------|---------|
| None | Using existing structure |

### Files to DELETE (8)
| File | Reason |
|------|--------|
| `/lib/twitter.ts` | Replaced by react-tweet |
| `/pages/guestbook.tsx` | Removing guestbook feature |
| `/pages/api/guestbook/index.ts` | Removing guestbook feature |
| `/pages/api/guestbook/[id].ts` | Removing guestbook feature |
| `/pages/api/auth/[...nextauth].ts` | Removing authentication |
| `/components/Guestbook.tsx` | Removing guestbook feature |
| `/components/SuccessMessage.tsx` | Only used by Guestbook |
| `/components/ErrorMessage.tsx` | Only used by Guestbook |

### Files to MODIFY (19)

**API Routes (3):**
| File | Changes |
|------|---------|
| `/pages/api/subscribe.ts` | Buttondown API |
| `/pages/api/subscribers.ts` | Buttondown API |
| `/pages/api/views/[slug].ts` | Add null check |

**Components (5):**
| File | Changes |
|------|---------|
| `/components/Tweet.tsx` | Replace with react-tweet |
| `/components/Subscribe.tsx` | Minor updates if needed |
| `/components/metrics/Newsletter.tsx` | Update Revue URL to Buttondown |
| `/components/Container.tsx` | Remove Guestbook nav link |
| `/components/MobileMenu.tsx` | Remove Guestbook menu link |

**Pages (2):**
| File | Changes |
|------|---------|
| `/pages/tweets.tsx` | Use react-tweet, remove API call |
| `/pages/blog/[slug].tsx` | Remove Twitter API, use react-tweet |

**Config (5):**
| File | Changes |
|------|---------|
| `/package.json` | All dependency updates |
| `/next.config.js` | Remove Preact alias, update image config |
| `/.env.example` | Update env var names |
| `/tsconfig.json` | Consider enabling strict mode |
| `/prisma/schema.prisma` | Prisma 5 compatibility |

**Lib (1):**
| File | Changes |
|------|---------|
| `/lib/prisma.ts` | Prisma 5 client updates |

**Other (4):**
| File | Changes |
|------|---------|
| `/contentlayer.config.ts` | Remove tweetIds field (optional) |
| `/pages/_app.tsx` | Remove SessionProvider, React 18 updates |
| `/pages/_middleware.ts` | Next.js 14 middleware format |
| `/layouts/blog.tsx` | Update Twitter discussion link |

---

## HARDCODED VALUES TO REVIEW

These are hardcoded values that may need updating:

| Location | Value | Type |
|----------|-------|------|
| `/pages/api/github.ts` | `leerob` | GitHub username |
| `/pages/api/gumroad.ts` | `sDpG`, `TifxZ` | Product IDs |
| `/pages/api/unsplash.ts` | `leerob` | Unsplash username |
| `/pages/api/youtube.ts` | `UCZMli3czZnd1uoc1ShTouQw` | YouTube channel ID |
| `/pages/tweets.tsx` | 23 tweet IDs | Static tweets |
| `/pages/index.tsx` | 4 YouTube video URLs | Static videos |
| `/components/Container.tsx` | `leerob.io` | Domain |
| `/components/Container.tsx` | `@leeerob` | Twitter handle |
| `/components/Footer.tsx` | Social media URLs | Profile links |
| `/components/metrics/Newsletter.tsx` | Revue URL | **BROKEN - update to Buttondown** |
| `/lib/analytics.ts` | `leerob.io` | Domain for Fathom |
| `/vercel.json` | Various redirects | External URLs |

---

## ENVIRONMENT VARIABLES

**Current (.env.example):**
```
UNSPLASH_ACCESS_KEY=
GOOGLE_PRIVATE_KEY=
GOOGLE_CLIENT_EMAIL=
REVUE_API_KEY=          # REMOVE
GUMROAD_API_KEY=
NEXT_PUBLIC_FATHOM_SITE_ID=
SPOTIFY_CLIENT_ID=
SPOTIFY_CLIENT_SECRET=
SPOTIFY_REFRESH_TOKEN=
OAUTH_CLIENT_KEY=       # REMOVE (no more auth)
OAUTH_CLIENT_SECRET=    # REMOVE (no more auth)
TWITTER_API_KEY=        # REMOVE
DATABASE_URL=
NEXTAUTH_URL=           # REMOVE (no more auth)
```

**Updated (.env.example):**
```
UNSPLASH_ACCESS_KEY=
GOOGLE_PRIVATE_KEY=
GOOGLE_CLIENT_EMAIL=
BUTTONDOWN_API_KEY=     # NEW (replaces REVUE_API_KEY)
GUMROAD_API_KEY=
NEXT_PUBLIC_FATHOM_SITE_ID=
SPOTIFY_CLIENT_ID=
SPOTIFY_CLIENT_SECRET=
SPOTIFY_REFRESH_TOKEN=
DATABASE_URL=
```

**Variables Removed:** 5 (REVUE_API_KEY, OAUTH_CLIENT_KEY, OAUTH_CLIENT_SECRET, TWITTER_API_KEY, NEXTAUTH_URL)
**Variables Added:** 1 (BUTTONDOWN_API_KEY)

---

## EXECUTION ORDER

### Step 1: Remove Guestbook & Auth (Clean Slate)
1. [ ] Delete `/pages/guestbook.tsx`
2. [ ] Delete `/pages/api/guestbook/index.ts`
3. [ ] Delete `/pages/api/guestbook/[id].ts`
4. [ ] Delete `/pages/api/auth/[...nextauth].ts`
5. [ ] Delete `/components/Guestbook.tsx`
6. [ ] Delete `/components/SuccessMessage.tsx`
7. [ ] Delete `/components/ErrorMessage.tsx`
8. [ ] Update `/pages/_app.tsx` - Remove SessionProvider
9. [ ] Update `/components/Container.tsx` - Remove Guestbook nav
10. [ ] Update `/components/MobileMenu.tsx` - Remove Guestbook link
11. [ ] Update `/prisma/schema.prisma` - Remove guestbook model
12. [ ] Remove `next-auth` from package.json

### Step 2: Fix Tweet Embedding (Twitter API → react-tweet)
1. [ ] Install `react-tweet` package
2. [ ] Replace `/components/Tweet.tsx` with react-tweet
3. [ ] Update `/pages/tweets.tsx` to use new Tweet component
4. [ ] Update `/pages/blog/[slug].tsx` to use new Tweet component
5. [ ] Delete `/lib/twitter.ts`

### Step 3: Fix Newsletter (Revue → Buttondown)
1. [ ] Replace Revue API in `/pages/api/subscribe.ts`
2. [ ] Replace Revue API in `/pages/api/subscribers.ts`
3. [ ] Update `/components/metrics/Newsletter.tsx` URL

### Step 4: Update Dependencies
1. [ ] Update React 17 → 18
2. [ ] Update Next.js 12 → 14
3. [ ] Update `next.config.js` for Next.js 14
4. [ ] Update Prisma 3 → 5
5. [ ] Update SWR 1 → 2
6. [ ] Update remaining dependencies
7. [ ] Run full test of all pages

### Step 5: Cleanup & Testing
1. [ ] Update `.env.example` (remove 5 vars, add 1)
2. [ ] Test newsletter subscription flow
3. [ ] Test tweet embedding on all pages
4. [ ] Verify all API routes work
5. [ ] Test dark mode, navigation, etc.
6. [ ] Final build test

---

## RISK ASSESSMENT

| Change | Risk | Mitigation |
|--------|------|------------|
| react-tweet integration | Low | Well-documented, by Vercel |
| Buttondown migration | Low | Similar API structure to Revue |
| React 17→18 | Medium | Test for hydration issues |
| Next.js 12→14 | Medium | Incremental testing |
| Prisma 3→5 | Low | Well-documented migration |
| Contentlayer | High | Test before upgrading Next.js |

---

## EXTERNAL SERVICES STATUS

| Service | Status | Action |
|---------|--------|--------|
| Revue Newsletter | ❌ DEAD | Replace with Buttondown |
| Twitter API | ⚠️ Paid only | Replace with react-tweet |
| Spotify API | ✅ Working | Keep, update if needed |
| GitHub API | ✅ Working | Keep |
| YouTube API | ✅ Working | Keep |
| Gumroad API | ✅ Working | Keep |
| Unsplash API | ✅ Working | Keep |
| Fathom Analytics | ✅ Working | Keep |
| PlanetScale/MySQL | ✅ Working | Keep, update Prisma |

---

## Sources

- [react-tweet documentation](https://react-tweet.vercel.app/)
- [Vercel blog on react-tweet](https://vercel.com/blog/introducing-react-tweet)
- [Buttondown API documentation](https://api.buttondown.email/v1/schema)
