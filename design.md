# Aura — Mobile App Design Document

## Concept

Aura is a vibe-scanning app that analyzes a user's social energy and generates a beautiful, shareable personality card. The experience is designed to be completed in under 30 seconds, producing an emotionally resonant result that users immediately want to share with friends. The core viral loop is: **scan yourself → share your card → friends scan themselves**.

---

## Brand Identity

- **App Name:** Aura
- **Tagline:** "What's your energy?"
- **Aesthetic:** Dark mode first, minimal, mystical, Gen-Z. Feels like a premium astrology or personality app.
- **Typography:** System font (SF Pro on iOS), bold headlines, light body text.
- **Color Palette:**

| Token | Dark Value | Purpose |
|---|---|---|
| `background` | `#0A0A0F` | Deep near-black background |
| `surface` | `#13131A` | Card and elevated surface |
| `foreground` | `#F0F0FF` | Primary text (cool white) |
| `muted` | `#6B6B8A` | Secondary / hint text |
| `primary` | `#8B5CF6` | Brand accent (electric violet) |
| `border` | `#1E1E2E` | Subtle borders |

Each Aura archetype has its own unique gradient pair used for the result card.

---

## Screen List

The app has exactly 3 screens, navigated sequentially with no tab bar.

### Screen 1: Hook (Landing)
The entry point. Full-screen dark background with a slowly pulsing animated gradient orb in the center. The goal is to create immediate curiosity.

**Content:**
- Animated glowing orb (purple/violet gradient) centered on screen
- Headline: `What's your Aura?` (large, bold, cool white)
- Sub-headline: `Discover your hidden social energy.` (muted, smaller)
- CTA Button: `✦ Scan My Vibe` (full-width, gradient background, rounded)
- Small footer text: `Takes 15 seconds. No sign-up.`

**Layout:** Vertically centered, generous padding. The orb takes up ~40% of screen height.

### Screen 2: Input (Questions)
Minimal input collection. Two questions only, presented cleanly.

**Content:**
- Back button (top-left)
- Step indicator: `1 of 2` / `2 of 2` (subtle dots)
- **Question 1:** `What's your name?` — a single text input field, auto-focused
- **Question 2:** `Pick your energy right now.` — a 4×2 grid of emoji options (8 emojis), each in a tappable rounded card
- Emojis: 🔥 ⚡ 🌊 🌙 🌿 💎 🌪️ ✨
- CTA Button: `Reveal My Aura →` (disabled until both questions answered)

**Layout:** Questions appear sequentially with a smooth slide-up animation. The emoji grid is a 4-column layout with equal spacing.

### Screen 3: Result (Aura Card)
The "wow" moment. A full-screen result with the shareable Aura card as the centerpiece.

**Content:**
- Animated card entrance (scale + fade in)
- **The Aura Card** (the shareable artifact):
  - Gradient background unique to the archetype
  - `✦ AURA` label (small, uppercase, letter-spaced)
  - `[Name]'s Aura is` (medium, muted white)
  - Archetype title (e.g., `Electric Dreamer`) — very large, bold
  - Analysis text (2-3 lines, insightful and slightly flattering)
  - Emoji icon of the selected energy
  - Subtle watermark: `aura.app`
- **Share Button:** `Share My Aura ↗` (full-width, prominent)
- **Viral Prompt:** `Send to a friend to scan them too →` (tappable, links to restart)
- **Retry Button:** `Scan Again` (ghost/outline style)

---

## Key User Flows

**Primary Flow (Scan → Share):**
1. User opens app → sees Hook screen with pulsing orb
2. Taps `Scan My Vibe` → slides to Input screen
3. Types name → taps an emoji → taps `Reveal My Aura`
4. Result card animates in with their Aura archetype
5. Taps `Share My Aura` → system share sheet opens with card image
6. Friend receives card → opens app → completes their own scan

**Retry Flow:**
1. On Result screen, user taps `Scan Again`
2. Returns to Input screen (or Hook screen) to try a different emoji

---

## Aura Archetypes (Personality Engine)

Each emoji maps to a unique archetype with a gradient and analysis text.

| Emoji | Archetype | Gradient Colors | Trait |
|---|---|---|---|
| 🔥 | Magnetic Strategist | `#FF6B35` → `#FF0080` | Intense, ambitious, magnetic |
| ⚡ | Electric Visionary | `#FACC15` → `#F97316` | Bold, fast-thinking, electric |
| 🌊 | Deep Empath | `#06B6D4` → `#3B82F6` | Intuitive, fluid, deeply feeling |
| 🌙 | Midnight Oracle | `#6366F1` → `#8B5CF6` | Mysterious, wise, quietly powerful |
| 🌿 | Grounded Healer | `#22C55E` → `#10B981` | Calm, nurturing, deeply trusted |
| 💎 | Rare Architect | `#A855F7` → `#EC4899` | Precise, visionary, one-of-a-kind |
| 🌪️ | Chaos Catalyst | `#F43F5E` → `#7C3AED` | Unpredictable, transformative, unforgettable |
| ✨ | Luminous Dreamer | `#E879F9` → `#818CF8` | Creative, radiant, magnetically optimistic |

---

## Navigation Architecture

The app uses a **stack navigator** (no tab bar). The root layout wraps a single stack with three routes:

- `/` → Hook screen (`index.tsx`)
- `/input` → Input screen (`input.tsx`)
- `/result` → Result screen (`result.tsx`)

Route params passed from Input → Result: `name` (string) and `emoji` (string key).

---

## Share Card Design

The share card is rendered as a styled `View` that can be captured as an image using `react-native-view-shot` (or a similar approach). The card dimensions are **1:1 square** (Instagram-friendly) with a bold gradient background, large archetype name, and the `aura.app` watermark. The share action uses the native share sheet via `expo-sharing` or `Share` from React Native.
