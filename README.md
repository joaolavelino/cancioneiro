# Cancioneiro

Cancioneiro is a practical solution born from real-world weekly needs. It serves as a personal laboratory to learn Fullstack Development using the Next.js ecosystem.

My goal is to oversee the entire software lifecycle: from initial scoping and architecture to deployment and field testing in a live environment (church services and rehearsals).

## 📘 Cancioneiro Project: Core Business Rules (v1.0)

1. The Song Catalog (Source of Truth)
   Version Control: Instead of duplicating songs, the system uses a Self-Relation. A "Master" song can have multiple "Versions" (e.g., Acoustic, Simplified). This maintains a clean search experience.

ChordPro Standard: All song content and custom verses must follow the [Chord]Lyrics format to ensure the UI can transpose keys dynamically.

Ownership: Every song is tied to a User. This allows for a private catalog that can be shared or kept personal.

2. The Setlist Engine (Events)
   Hybrid Items: An EventItem is the most flexible part of the app. It supports three states:

Catalog Link: A direct pointer to a song in the database.

Custom Text: A one-off text block (e.g., "Welcome Speech").

The Decoration (Hybrid): A catalog song (e.g., "Hallelujah") combined with custom text (e.g., "Daily Verse").

Ordered Sequence: All items in an event are governed by a position (Integer), allowing for drag-and-drop reordering.

3. Musical Adaptability (The "Musician" Rules)
   Base vs. Performance Key: The Song stores the baseKey (original). The EventItem stores a transposeOffset.

User Preferences: Because different singers have different ranges, the UserSongPreference table tracks:

Favorite Songs: Quick access for the user.

Personal Key: The user’s specific preferred key for a song, which overrides the baseKey in their personal view.

4. Categorization (Tags)
   Color-Coded Metadata: Tags are used for liturgical seasons (Advent, Lent) or genres (Pop, Rock).

Unique Constraint: To prevent data rot, tag names are unique. You cannot have two tags named "Sunday" with different IDs.

🛠️ Technical Stack Alignment
Database: PostgreSQL (via Docker).

ORM: Prisma 7 (using prisma.config.ts for environment safety).

Type Safety: Strict TypeScript typing across all relations to prevent runtime crashes during Mass.

## NEXT.js Documentation

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
