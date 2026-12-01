# Lâle - Turkish Word Garden

Lâle is a Turkish vocabulary learning app for flashcards, grammar practice,
conjugation lookup, stories, and text-to-speech reading.

## Table of contents

- [Getting started](#getting-started)
- [How to use Lâle](#how-to-use-lâle)
  - [Garden](#garden)
  - [Vocabulary](#vocabulary)
  - [Grammar](#grammar)
  - [Conjugation](#conjugation)
  - [Story](#story)
  - [Read aloud](#read-aloud)
  - [Review](#review)
  - [Library](#library)
- [Planting and translating words](#planting-and-translating-words)
- [How review scheduling works](#how-review-scheduling-works)
- [Installing Lâle](#installing-lâle)
- [Data and privacy](#data-and-privacy)
- [Pronunciation setup](#pronunciation-setup)
- [Troubleshooting](#troubleshooting)
- [For developers](#for-developers)

## Getting started

### Requirements

- Node.js 18 or newer
- npm

### Run locally

```bash
npm install
npm run dev
```

Open the address printed by Vite, normally `http://localhost:5173`.

## How to use Lâle

Use the navigation bar across the top of the app. The available sections are:

| Section | Purpose |
| --- | --- |
| Garden | View progress and start a scheduled or custom review |
| Vocabulary | Browse the built-in Turkish dictionary and practice categories |
| Grammar | Work through lessons and quizzes |
| Conjugation | Search Turkish verbs or meanings |
| Story | Read and hear short Turkish stories |
| Read aloud | Hear custom Turkish or English text |
| Review | Practice flashcards that are due |
| Library | Search, inspect, conjugate, or remove saved words |

### Garden

The Garden is the starting page and overview of your learning progress.

- **Review now** starts a review of words that are due.
- **Plant a word** opens the word entry form.
- **Revisit mastered** practices every word at mastery level 5.
- **Practice all words** practices the complete saved vocabulary without
  waiting for the scheduled review date.
- **Day streak** shows consecutive days on which you graded a practice
  activity.
- **Best streak** shows your longest recorded streak.
- **Words planted** shows how many words are in your garden.
- The tulip grid visually represents the mastery level of saved words.

When no words are due, the Garden says that the garden is well tended.

### Vocabulary

The Vocabulary section contains a searchable built-in dictionary and
categories such as greetings, family, food, and everyday objects.

To use a category:

1. Select a category card.
2. Review the Turkish word and English meaning.
3. Add a word to your garden with its **Add** control.
4. Select **Practice this category** to begin shuffled category flashcards.

During category practice, tap or click a card to reveal the answer. Select
**Knew it** or **Didn't know it** to grade the card. Words are also saved to
the garden while you practice them.

Use the dictionary search field to search the built-in vocabulary directly.

### Grammar

The Grammar section organizes lessons by level. Select a level, select a
lesson from the sidebar, read the lesson, and complete the quiz.

For each quiz question:

1. Select an answer.
2. Review whether the answer is correct and read the explanation.
3. Use the navigation controls to move between questions.
4. Use the shuffle control to start a new set of quiz questions.

Completed lessons are marked in the lesson list and saved locally in the
browser.

### Conjugation

Use the Conjugation search box to look up a Turkish word or English meaning.
Select a suggestion or use the arrow keys and Enter key to choose it.

The result page shows the word's meaning and available conjugation forms.
You can also open conjugation details for a saved word in the Library.

### Story

The Story section provides short Turkish stories.

1. Select a story title.
2. Read the Turkish text.
3. Scroll to the English translation below it.
4. Review the vocabulary note at the end.
5. Select **Play Turkish** to hear the story.
6. Adjust the reading speed with the speed control.

Select **Stop** to cancel playback.

### Read aloud

Read aloud turns text into spoken Turkish or English.

1. Choose **Turkish** or **English** as the reading language.
2. Paste or type text in the text box.
3. Select **Read** to start repeated playback.
4. Select **Stop** to end playback.

Additional controls:

- Adjust playback speed with the speed control.
- Select a word in the text area to start playback from that word.
- Select text with the mouse or touchscreen and choose **Repeat selection**
  to loop only the selected passage.
- When playback is active, the word being read is highlighted.

Read aloud repeats text until it is stopped. It depends on browser
text-to-speech support and an installed voice for the selected language.

### Review

A review card shows an English prompt on the front. Tap or click it to reveal
the Turkish answer.

- Select **Knew it** when you answered correctly.
- Select **Didn't know it** when you need more practice.
- Use the previous and next controls to move through cards.
- Use **Play All** to have the app speak all cards in the shuffled queue.

The review is shuffled each time, and each answer updates the card's mastery
level and next review date. A skipped card does not count as a correct or
incorrect answer.

### Library

The Library contains every saved word.

- Use **Search** to match Turkish or English text.
- Select **Conjugation** to open conjugation information for that Turkish word.
- Select the remove (**X**) button to delete a word.

Deleting a word also removes it from the Garden and review schedule.

## Planting and translating words

Select **Plant a word** on the Garden.
Enter both required fields:

- **Turkish word**
- **Meaning (English)**

You may type in either field. After a short pause, Lâle looks for a matching
translation and fills the other field. Translation lookup is automatic and
skips a field that you have edited manually.

Optional fields:

- **Picture**: enter or paste an emoji. Lâle also suggests an emoji for known
  Turkish words.
- **Notes**: add an example sentence, pronunciation note, gender, or memory aid.

Select **Add to garden** to save the word.

Translation lookup first checks Lâle's built-in Turkish-English and
English-Turkish dictionaries. Unknown words may then use MyMemory online
translation lookup. If no match is available, enter both meanings manually.

## How review scheduling works

Each saved word has a mastery level from 0 to 5.

| Level | Next review |
| --- | --- |
| 0 | Immediately, in the review queue |
| 1 | 1 day |
| 2 | 3 days |
| 3 | 7 days |
| 4 | 14 days |
| 5 | 30 days |

The **Knew it** action raises the mastery level by one, up to level 5.
The **Didn't know it** action lowers it by one, down to level 0.

Home review mode includes only cards whose scheduled date has arrived.
**Revisit mastered** and **Practice all words** are on-demand and ignore the
scheduled due date.

## Installing Lâle

On a deployed HTTPS site, you can install Lâle as a Progressive Web App.

### Desktop

- **Chrome or Edge:** open the browser menu and select **Install app** or
  **Apps > Install this site as an app**.
- **Safari:** use **File > Add to Dock** if supported.

### iPhone or iPad

1. Open Lâle in Safari.
2. Tap **Share**.
3. Tap **Add to Home Screen**.

### Android

1. Open Lâle in Chrome.
2. Open the browser menu.
3. Tap **Install app** or **Add to Home screen**.

After the app shell and assets have been cached, Lâle can reopen offline.
Existing cards, progress, streaks, and completed grammar lessons remain
available. Online translation lookup requires an internet connection.

## Data and privacy

By default, Lâle stores data only in the current browser:

- `lale_words`: saved words and review progress
- `lale_meta`: current streak and best streak
- `lale_grammar`: completed grammar lesson IDs

Data is scoped by website origin, including protocol, domain, and port.
Data from `localhost:5173` is separate from data on another address or a
deployed site.

Clearing site data or private-browsing history can remove saved progress.
Lâle does not provide account-based cloud synchronization. Export and import
features are not included.

If remote repository mode is enabled for development (`VITE_USE_API=true`),
word and metadata storage may use the configured API instead of localStorage.

## Pronunciation setup

Lâle uses the browser's built-in `speechSynthesis` API. No API key or speech
service account is required. Available voices vary by browser and operating
system.

- **Windows 10/11:** open **Settings > Time & Language > Language & region**,
  add **Turkish**, and install speech features.
- **macOS:** open **System Settings > Accessibility > Spoken Content**, open
  voice settings, find a Turkish voice, and download it.
- **iPhone/iPad:** open **Settings > Accessibility > Spoken Content > Voices**,
  select Turkish, and download a voice.
- **Android:** open **Settings > Languages & input > Text-to-speech output**,
  open the speech engine settings, and install Turkish voice data.

If you hear no Turkish audio, select the browser language settings and ensure
that a Turkish voice is enabled and downloaded.

## Troubleshooting

**The app does not open locally**

- Confirm Node.js 18+ is installed.
- Run `npm install` again.
- Start the app with `npm run dev`.
- Open the URL printed in the terminal.

**My words are missing**

- Check that you are on the same website address and port.
- Do not run private-browsing mode if you need long-term storage.
- Avoid clearing site data.

**A translation did not appear**

- Wait briefly while lookup runs.
- Check the internet connection.
- Type the Turkish word or English meaning manually.
- MyMemory may be temporarily unavailable or rate-limited.

**There is no pronunciation audio**

- Confirm that your browser supports speech synthesis.
- Install and enable a Turkish voice.
- Check device volume and silent mode.
- Try a different browser.

**The installed app is not updating**

- Close all open copies of the app and reopen it.
- Reload the deployed site once while online.
- Reopen the installed app after the new cache has been activated.

## For developers

### Commands

```bash
npm run dev       # Start the Vite development server
npm run build     # Create the production build in dist/
npm run preview   # Preview the production build locally
npm run typecheck # Run the TypeScript checker
npm test          # Run the Vitest test suite
```

### Production build

```bash
npm run build
```

Deploy the generated `dist/` folder to Netlify, Vercel, GitHub Pages, or a
static web server. HTTPS is required for installation and service-worker
offline support.

### Project structure

```text
src/
  App.tsx                 App state and screen routing
  components/             Screens and reusable interface components
  data/                   Vocabulary, grammar, stories, and conjugations
  hooks/                  Flashcard and autoplay hooks
  repositories/            Local and optional remote storage adapters
  services/               Speech, translation, and storage helpers
  styles/                 Shared theme values
  utils/                  Flashcard and identifier helpers
public/
  manifest.webmanifest    Installable app metadata
  sw.js                   Offline application cache
  icons/                  App icons
```
