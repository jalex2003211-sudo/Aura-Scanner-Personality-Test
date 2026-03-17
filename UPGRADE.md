# Aura Upgrade: From MVP to Viral Social App

## Overview

The original Aura MVP was a single-flow app: scan yourself → get result → share. The upgrade transforms it into a full social experience with friend scanning, compatibility matching, and shareable image cards. This document outlines the 12 new archetypes, new screens, viral mechanics, and implementation strategy.

---

## The 12 Aura Archetypes

Each archetype has a unique personality, color palette, and compatibility profile. The archetypes are designed to feel flattering, insightful, and shareable.

| Emoji | Archetype | Core Trait | Strength | Weakness | Gradient | Vibe |
|---|---|---|---|---|---|---|
| 🔥 | The Strategist | Calculated ambition | Visionary leadership | Can seem cold | `#FF6B35 → #FF0080` | Intense, focused |
| ⚡ | The Visionary | Future-forward thinking | Innovation | Impatient | `#FACC15 → #F97316` | Electric, bold |
| 🌊 | The Empath | Deep emotional intelligence | Intuitive wisdom | Easily overwhelmed | `#06B6D4 → #3B82F6` | Flowing, calm |
| 🌙 | The Oracle | Quiet wisdom | Mysterious depth | Hard to read | `#6366F1 → #8B5CF6` | Mystical, introspective |
| 🌿 | The Healer | Nurturing presence | Grounding energy | Self-sacrificing | `#22C55E → #10B981` | Peaceful, grounded |
| 💎 | The Architect | Rare precision | Visionary builder | Perfectionist | `#A855F7 → #EC4899` | Elegant, refined |
| 🌪️ | The Catalyst | Transformative chaos | Magnetic disruption | Unpredictable | `#F43F5E → #7C3AED` | Chaotic, energetic |
| ✨ | The Luminary | Radiant optimism | Inspiring presence | Naive idealism | `#E879F9 → #818CF8` | Bright, uplifting |
| 🎭 | The Charmer | Social magnetism | Natural connector | Superficial | `#EC4899 → #F43F5E` | Playful, engaging |
| 🧠 | The Sage | Intellectual depth | Analytical brilliance | Overthinking | `#3B82F6 → #6366F1` | Thoughtful, cerebral |
| 🚀 | The Pioneer | Adventurous spirit | Risk-taker energy | Reckless | `#F97316 → #FACC15` | Daring, pioneering |
| 🎨 | The Creator | Artistic expression | Imaginative genius | Scattered focus | `#EC4899 → #A855F7` | Creative, expressive |

---

## New Screens & Flows

### Screen 1: Home/Menu
After the initial hook, users land on a menu screen with three options:

- **My Aura** — Scan yourself (original flow)
- **Friend's Aura** — Scan a friend's aura
- **Compatibility** — Compare two auras and see % match

Each option has a compelling sub-headline and icon.

### Screen 2: Friend Aura Scan
Identical to the original input screen but with the prompt: "What's your friend's name?" and "Pick their energy." Results in a friend's Aura card with a "Send to [Friend]" share button.

### Screen 3: Compatibility Screen
After scanning two auras (yours and a friend's), show:

- Two Aura cards side-by-side (small)
- Compatibility percentage (0-100%)
- Compatibility breakdown (e.g., "You're both visionary thinkers but approach problems differently")
- A large "Compatibility Card" showing both archetypes with a shared gradient
- Share button: "Share Our Compatibility"

### Screen 4: Shareable Card (Enhanced)
The result card is now a high-quality image that can be captured and shared. The card includes:

- Archetype title and emoji
- User's name
- Personality analysis
- Unique gradient background
- `aura.app` watermark
- Optional: Compatibility info if comparing two auras

---

## Viral Mechanics

### 1. Social Comparison Loop
Users scan themselves, then immediately want to scan friends to compare. This creates a natural network effect.

### 2. Compatibility Matching
"What's your aura compatibility with me?" becomes a reason to send the app to friends. High compatibility scores create positive social reinforcement.

### 3. Shareable Image Cards
Unlike text shares, image cards are more likely to be saved and reshared on Instagram Stories, TikTok, and messaging apps.

### 4. Results Counter
Display "Join 12,847 people who've scanned their Aura" on the home screen. This creates FOMO and social proof.

### 5. Viral Prompts
On every result screen, include:
- "Send to [Friend] to see if you're compatible"
- "Scan your best friend's aura"
- "Challenge: Find someone with your exact aura"

---

## Technical Implementation

### Personality Engine Expansion

The `aura-engine.ts` file will be expanded to include:

```typescript
type AuraArchetype = {
  emoji: string;
  label: string;
  title: string;
  analysis: string;
  gradient: [string, string];
  textColor: string;
  strengths: string[];
  weaknesses: string[];
  compatibilityWeights: Record<string, number>; // 0-100 for each archetype
};
```

Each archetype has a `compatibilityWeights` object that defines how compatible it is with other archetypes. For example:

```typescript
compatibilityWeights: {
  "🔥": 85,  // High compatibility with The Strategist
  "⚡": 70,  // Medium compatibility with The Visionary
  "🌊": 60,  // Lower compatibility with The Empath
  // ... etc
}
```

### Compatibility Algorithm

```typescript
function calculateCompatibility(aura1: string, aura2: string): number {
  const arch1 = getAura(aura1);
  const arch2 = getAura(aura2);
  
  const weight1 = arch1.compatibilityWeights[aura2] || 50;
  const weight2 = arch2.compatibilityWeights[aura1] || 50;
  
  return Math.round((weight1 + weight2) / 2);
}
```

### Shareable Card Generation

Using `react-native-view-shot`, capture the Aura card as a PNG image and share it via the native share sheet. The card will be optimized for Instagram Stories (1080x1920px) and messaging apps (1080x1080px).

### Results Counter

Store scan count in AsyncStorage and increment on every result. Display on the home screen with a formatted number (e.g., "12.8K").

---

## Navigation Structure

```
Home (Menu)
├── My Aura (original flow)
│   ├── Input
│   └── Result
├── Friend's Aura
│   ├── Friend Input
│   └── Friend Result
└── Compatibility
    ├── Select Your Aura
    ├── Select Friend's Aura
    └── Compatibility Result
```

---

## Design Principles

- **Minimal friction**: Every screen should have a clear CTA
- **Social comparison**: Always show how your aura compares to others
- **Shareable moments**: Every result should be Instagram/TikTok ready
- **Viral hooks**: Every screen should prompt the user to invite a friend
- **Fast completion**: The entire flow should take under 60 seconds

---

## Success Metrics

- **Share rate**: % of users who share their aura card
- **Friend invites**: Average number of friends scanned per user
- **Repeat engagement**: % of users who return to scan again
- **Network growth**: Viral coefficient (how many new users each user brings)

The goal is to achieve a viral coefficient > 1.0, meaning each user brings more than one new user to the app.
