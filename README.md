# SportMatch — Find Your Sports Partner

> A Tinder-style mobile app for finding sports partners — built with React Native, Expo, and Supabase.

![React Native](https://img.shields.io/badge/React_Native-0.81-61DAFB?style=flat-square&logo=react)
![Expo](https://img.shields.io/badge/Expo-54-000020?style=flat-square&logo=expo)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=flat-square&logo=supabase)

---

## Overview

SportMatch connects people through sport. Users create a profile, select their sports and skill level, and swipe through nearby players — swipe right to send a match request, left to skip. When both players match, a chat opens so they can arrange a game.

Monetized via in-app purchases (RevenueCat) for premium features like unlimited swipes and profile boosts.

## Features

- **Discovery**
  - Swipe card interface to browse sports profiles
  - Filter by sport, skill level, and location

- **Matching**
  - Mutual match detection with animated match modal
  - Matches list with last message preview

- **Chat**
  - Real-time messaging between matched players via Supabase Realtime

- **Profile**
  - Sport preferences and skill level
  - Profile photo and bio

- **Monetization**
  - In-app purchases via RevenueCat (premium subscription)

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React Native 0.81 + Expo 54 |
| Navigation | Expo Router (file-based) |
| Language | TypeScript |
| Backend & DB | Supabase (PostgreSQL + Auth + Realtime) |
| State | Zustand |
| Animations | React Native Reanimated |
| UI | Expo Linear Gradient + Expo Vector Icons |
| Payments | RevenueCat (react-native-purchases) |

## Project Structure

```
app/
  (auth)/         — login & register screens
  (tabs)/         — main tab navigation
    index.tsx     — swipe discovery feed
    matches.tsx   — matches list
    profile.tsx   — user profile
  chat/[matchId]  — real-time chat screen
components/
  SwipeCard.tsx   — swipeable player card
  MatchModal.tsx  — it's a match! animation
lib/
  supabase.ts     — Supabase client
  theme.ts        — design tokens
  constants.ts    — app-wide constants
stores/
  authStore.ts    — Zustand auth state
types/
  index.ts        — TypeScript definitions
```

## Getting Started

```bash
# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Fill in: EXPO_PUBLIC_SUPABASE_URL, EXPO_PUBLIC_SUPABASE_ANON_KEY

# Start the development server
npx expo start
```

Scan the QR code with Expo Go (iOS/Android) or run on a simulator.

---

*Built with [Claude Code](https://claude.ai/code) — AI-accelerated development.*
