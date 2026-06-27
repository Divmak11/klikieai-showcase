# KlikieAI — AI Character Conversation Platform

An AI-powered character conversation app where users sign up, choose a character, and have natural conversations with persistent memory and consistent personality.

**Not a ChatGPT wrapper.** The conversation layer was engineered from the ground up — characters remember past conversations, maintain personality across sessions, and resist user attempts to break the persona.

## Traction

| Metric | Value |
|--------|-------|
| Downloads | 4,000+ |
| Signups | 2,800+ |
| Daily Active Users | 100 |
| Paying Subscribers | 8/month |

## What Made It Work

### Persistent Memory & Context Management
Characters maintain long-term memory across sessions. The context pipeline manages conversation history, personality anchors, and relationship progression — so a character remembers what you talked about last week and responds accordingly.

### Behavior Guardrails
Strict personality retention system with guardrails preventing behavior drift. Users deliberately tried to break character personas through adversarial prompts — the system maintained consistency.

### Context-Aware Image Triggers
The standout feature: AI message intent is analyzed in real-time and matched against tagged image contexts. When the conversation reaches a certain mood or topic, contextually appropriate images are delivered automatically.

**Example:** A casual introductory message triggers a friendly generic image. A deeper, more personal conversation triggers a more intimate, comfortable image. The matching considers conversation depth, emotional tone, and topic context.

### Voice Integration
Character voice responses for immersive conversations.

### Free & Paid Tiers
Subscription model with free usage limits and paid unlimited access.

## Architecture

```
User message → Context assembly (memory + personality + history)
→ LLM generation with behavior constraints
→ Response analysis (intent + mood classification)
→ Image trigger matching (intent ↔ tagged image contexts)
→ Delivery (text + optional image + optional voice)
```

## Tech Stack

- **Frontend:** Flutter (cross-platform)
- **Backend:** Firebase (Auth, Firestore, Storage, Cloud Functions)
- **AI:** OpenAI API with custom prompt engineering pipeline
- **Monetization:** In-app subscription billing

## Characters

10-20 original fictional characters, each with:
- Defined personality traits and communication style
- Backstory and relationship progression arc
- Tagged image library for context-aware visual responses
- Voice profile

## Status

Removed from Google Play Store after deprioritizing maintenance. Codebase, full user database (2,800+ accounts), and architecture documentation preserved.

This was my first production AI product — and where I developed the context engineering methodology I now use across everything I build.

---

*Code is in a private repository. This repo documents the product, architecture, and technical decisions.*

*Built by [Divyam Makar](https://github.com/Divmak11) | [LinkedIn](https://www.linkedin.com/in/divyammakar1598/)*
