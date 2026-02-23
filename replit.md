# HubFlow — Creator-First Messaging & Monetization Platform

## Overview
HubFlow is a creator-first platform designed to empower creators by centralizing their audience within a private, monetizable messaging environment. It features intelligent automation (LinuX AI) and offers creators full control over their interactions and content. The platform aims to provide a powerful interface for creators, a seamless experience for fans, and an invisible AI agent (LinuX) that facilitates sales.

Key capabilities include a comprehensive dashboard with AI control, fan intelligence, campaign runner, a Telegram Premium-style chat UI, full creator profiles with monetization features (tips, subscriptions), an explore/discovery page, and a financial dashboard with multi-currency support (USDT TRC20, Stripe). The platform also incorporates a sophisticated LinuX AI Engine for decision-making, fan state management, and content delivery, alongside robust Stripe integration for payments and subscriptions.

## User Preferences
- **Communication style:** Simple, everyday language (French-friendly)
- **Dev approach:** Autonomous, thorough, minimal interruptions
- **Deployment target:** Replit publishing
- **Core philosophy:** Put as much as possible in frontend; backend handles data + API calls
- **Timeline:** Groundwork now (Dec 2024), full launch 2026

## System Architecture

### UI/UX Decisions
The platform features a dark theme (`#0B0B0D` background, `#E53935` red accent) with glass effects for cards using `backdrop-blur`. Typography uses Inter for UI/Body and Outfit for display, with JetBrains Mono for data. Components are built using `shadcn/ui` (Radix primitives) with a dark mode first approach. The chat UI is designed in a Telegram Premium style with message bubbles, emoji reactions, stickers, read receipts, and typing indicators. Creator profiles include hero banners, avatars, detailed edit modals, and public previews.

### Technical Implementations
- **Onboarding:** A 6-step onboarding process for creators, including profile setup, media uploads, pricing definition, and identity verification (KYC).
- **Content System:** Creators can define custom content categories (free, paid, mixed) with metadata like intention (discovery, engagement, conversion) and price. LinuX AI utilizes this metadata to optimize content delivery based on fan state.
- **Chatty AI Engine:** The conversational AI auto-selling agent (`server/chatty/`), replacing the earlier LinuX concept, with a modular architecture:
    -   `types.ts` - FanProfile, VaultItem, MessageEvent, ChattyDecision, CreatorSettings types
    -   `states.ts` - Fan state machine (NEW, WARM, HOT, COOLDOWN, INACTIVE) with transition rules
    -   `scorer.ts` - Pattern-based fan scoring (intent patterns: price_inquiry, purchase_intent, exclusive_interest, etc.) with learning reinforcement
    -   `decision.ts` - Sell decision logic with timing guards, objective/strategy determination
    -   `vaultSelector.ts` - Content selection based on fan state and tag matching
    -   `topics.ts` - French conversation humanization topics by category (light_fun, relationship_building, tease_transition, spicy_contextual, deep_soft, reactivation)
    -   `guardrails.ts` - Anti-spam protections (rate limiting, cooldown enforcement, forbidden words, sale timing)
    -   `journal.ts` - Action logging with pattern reinforcement learning
    -   `engine.ts` - Main brain combining all modules, manages fan profiles and creator settings in memory
    -   `gateway.ts` - Socket.IO WebSocket gateway for real-time Chatty events
    -   API routes: GET /api/chatty/status, POST /api/chatty/pause, POST /api/chatty/resume, POST /api/chatty/message, GET /api/chatty/fan/:fanId, POST /api/chatty/settings, POST /api/chatty/payment
    -   Includes strict guardrails to prevent aggressive sales tactics and ensure a positive fan experience.
    -   Tracks fan intelligence (state, score, interests, behaviors) and chatty actions (log of AI decisions).
- **Inbox UI:** 3-panel layout with MessageComposer (media upload + PPV mode), PPVBlurCard for locked content, MediaPreviewCard with edit toolbar, real-time Chatty integration via Socket.IO
- **Financial System:**
    -   Commission model applied to various revenue streams (PPV, subscriptions, tips).
    -   Wallet system with `balance_available` and `balance_pending`, transaction logging, and a hold period before funds become available.
    -   Stripe Checkout for payments and Stripe Connect for creator payouts.
- **Profile Management:** Public creator profiles display banners, avatars, badges, bio, social links, and subscription CTAs. Creators have an extensive edit profile interface for identity, media, offers, LinuX settings, monetization, external links, and privacy.
- **Discovery:** An "Explore" tab with search functionality and categories (Popular, Trending, New, For You) to discover creators, displayed in a grid layout.
- **Pricing & Plans:** Tiered subscription plans (Free, Starter, Agency, Elite) with varying LinuX credits, log access, and features, designed to trigger upgrades as creators grow.

### System Design Choices
- **Frontend:** React 18, TypeScript, Vite, Wouter, React Query, `shadcn/ui`, Tailwind CSS.
- **Backend:** Node.js, Express, TypeScript, Drizzle ORM, PostgreSQL (Neon).
- **AI Integration:** OpenAI API for text generation.
- **Real-time:** Socket.IO for presence and notifications, WebSockets for live chat.
- **Workers:** Redis queue (BullMQ) for background jobs like webhook processing, hold-release cron, and payout processing.
- **Data & Metadata:** Extensive metadata for content (`tags`, `tone`, `intent_tags`, `freshness`) and detailed fan notes (`fan_intelligence`) for personalization and AI decision-making.
- **Security:** PII encryption, S3 signed URLs, rate limiting, audit logs for LinuX, creator controls (block lists, forbidden words), and opt-in toggles for auto-send features.

## External Dependencies

-   **Replit Auth:** For user authentication.
-   **Stripe:** For payment processing, subscriptions, and creator payouts (Stripe Connect).
-   **PostgreSQL (Neon):** The primary database.
-   **OpenAI API:** For AI text generation.
-   **S3-compatible storage (DigitalOcean/Wasabi/AWS):** For media storage.
-   **Redis:** For queuing background jobs and caching.
-   **Socket.IO:** For real-time communication.