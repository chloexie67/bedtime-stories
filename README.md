# Bedtime Stories

Bilingual bedtime stories read in a family member's own voice, so children of immigrant families can learn English without losing the language their grandparents speak.

Built in 36 hours at **Cal Hacks 13** (October 2026) with [Cartesia](https://cartesia.ai) voice AI.

## The idea

Many immigrant kids hear one language at home and another at school. A parent or grandparent records a short voice clip once, and the app clones their voice. From then on, that voice reads bedtime stories line by line in Mandarin and English, names objects in the child's room, and helps with tricky English sounds.

## Features

- **Story reader:** short picture-book stories ("Little Moon Goes to Sleep", "Three Red Apples") read in the cloned voice, with Chinese characters, pinyin and English for each line. Stories are personalized to the chosen family member (奶奶, 外婆, 爷爷, 外公, 妈妈, 爸爸).
- **Say goodnight to your room:** before the story, the child points the camera at things in their room. Claude's vision model picks the object from an approved word list, and the family member's voice says goodnight to it (晚安，小熊。 "Good night, teddy bear").
- **Point and name:** the same camera feature as a vocabulary game, with each word in both languages.
- **Articulation coach:** when a sound that's hard for Mandarin speakers plays (like *th* or *v*), a mouth diagram appears in time with the audio, driven by Cartesia's phoneme timestamps, followed by a slow practice replay.

## Safety by design

- The cloned voice can only say **approved content**. The client sends story and word ids, never free text, so nobody can make a family member's voice say something else.
- Object recognition uses forced tool use with a fixed list of words, so the model can only answer with a word from that list or "not sure".
- Voices can be deleted at any time.

## Tech

| Part | Stack |
|---|---|
| Frontend | React, TypeScript, Vite |
| Backend | Node.js, Express, TypeScript |
| Voice | Cartesia voice cloning, text-to-speech with phoneme timestamps, accent control |
| Vision | Claude (Anthropic API) for point-and-name |

Supported clone languages: Mandarin, English, Vietnamese, Spanish, Tagalog, Korean, Hindi, Arabic, Russian, Portuguese, French, Japanese, German, Italian and Ukrainian. The stories themselves are currently Mandarin and English.

## Running it

```bash
# Backend
cd backend
cp .env.example .env      # add your CARTESIA_API_KEY and ANTHROPIC_API_KEY
npm install
npm run dev               # http://localhost:8787

# Frontend (in a second terminal)
cd frontend
npm install
npm run dev               # http://localhost:5173 (use npm run dev:https to test the camera on a phone)
```

## My role

I worked on the backend: the Express API, the Cartesia integration for voice cloning and streaming speech, and the approved-content model that keeps the cloned voice limited to stories and vocabulary.
