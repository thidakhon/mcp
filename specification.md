Flashcards App — Software Specification (MVP → Extensible)

Audience: beginner developer building for students (you).
Tech: TypeScript + Vite + React.
Persistence (MVP): browser localStorage (no accounts).
Extensibility: clear notes for adding a JSON API later.

1. Goal / Summary

A lightweight, student-focused web app to learn Spanish vocabulary using single-word flashcards.
Core flows: study by flipping cards, mark right/wrong, redo missed cards, and run quizzes (multiple choice + fill-in). Track simple stats and persist them locally.

2. High-level MVP Features

Import small deck (JSON) and built-in starter deck.

Single-word Spanish card with English translation (flip to reveal).

After flip: two buttons — Wrong / Right (keyboard shortcuts supported).

Track which cards were marked wrong this session and across sessions.

Redo mode: study only the cards you have not mastered.

Quiz/Test mode: Multiple choice (4 options) and Fill-in-the-blank (fuzzy match).

Statistics page: totals, correct/incorrect counts, accuracy %, per-card stats.

Responsive (mobile-first), accessible (keyboard + screen reader basics), dark/light theme toggle.

Import/export decks (JSON). Simple future-ready data model so a JSON API can be added later.

3. Non-functional requirements

Runs entirely client-side (MVP).

Works offline for already loaded decks.

Progressive enhancement for smaller screens.

Minimal external dependencies.

Readable, maintainable TypeScript + functional React components.

Tests: unit tests for core logic (card flipping, scoring, persistence) and simple integration tests for flows.

4. Data model (localStorage schema + example)
TypeScript types
// src/types.ts
export type CardID = string; // uuid or slug

export type Card = {
  id: CardID;
  spanish: string;        // single word
  english: string;
  partOfSpeech?: string;  // e.g., noun, verb
  gender?: 'masculine'|'feminine'|'neuter'|null; // null if N/A
  example?: { es: string; en?: string };
  audioUrl?: string;
  imageUrl?: string;
  phonetic?: string;
  createdAt: string;
};

export type CardStats = {
  cardId: CardID;
  seen: number;
  correct: number;
  incorrect: number;
  lastSeen?: string;
  lastResult?: 'correct'|'incorrect';
  streak?: number; // consecutive correct
};

export type Deck = {
  id: string;
  name: string;
  description?: string;
  cards: Card[];
  createdAt: string;
};

export type AppState = {
  decks: Record<string, Deck>;
  stats: Record<string, CardStats>; // keyed by cardId
  wrongQueue: CardID[];             // persisted queue of cards marked wrong
  settings: {
    theme: 'light'|'dark'|'system';
    keyboardShortcuts: boolean;
    fuzzyMatchTolerance: number; // 0..1
  };
};

localStorage layout

flashcards:v1 → JSON.stringify(AppState)
(Keep versioning in key to allow migrations later.)

5. Core UI Screens & Components

(Use React + simple componentization; prefer function components + hooks.)

Screens

Home — choose Deck / Study / Quiz / Stats / Import.

Study — main study screen showing one card at a time with flip, Wrong/Right buttons.

Redo — study mode filtered to wrong/pending cards.

Quiz — choose Multiple Choice or Fill-in.

Stats — overview and per-card drill-down.

DeckManager — import/export decks, delete deck, add card.

Settings — theme, keyboard shortcuts, reset progress.

Key Components

CardView — shows front (spanish) and back (english + details). Props: card, flipped, onFlip.

FlipButton — triggers flip (supports keyboard).

ResultButtons — Wrong / Right buttons with accessible labels.

ProgressBar — session progress indicator.

QuizMultipleChoice — generates choices, handles selection feedback.

QuizFillIn — typed input with fuzzy matching logic.

DeckImporter — validates JSON, preview, import.

StatsTable — sortable table of card stats.

Toast — small non-modal feedback for actions (saved, imported).

Header & Footer — navigation and deck selector.

6. UX / Interaction details
Study flow

Load deck → shuffle deck order by default.

Show first card Spanish word (front).

Keyboard: Space to flip; ←/→ to move previous/next (only after marking? configurable).

Flip reveals English and extra fields (part-of-speech, article/gender, example sentence, audio, phonetic).

Below back: Wrong (X) and Right (✓) buttons.

Keyboard: X = mark wrong, V = mark right.

On Wrong:

Append card ID to wrongQueue if not present.

Increment incorrect and reset streak.

On Right:

Increment correct, increment streak. If card was in wrongQueue, optionally remove or keep (configurable).

After choosing, auto-advance to next card (configurable). Show subtle color / animation (green for right, red for wrong) — brief only; do not reveal correct/incorrect text (since user provides it).

Redo mode

Option to start Redo where only cards in wrongQueue are studied (persisted across sessions).

User can “clear” wrongQueue per card or bulk.

Quiz mode

Multiple choice:

Show Spanish word; generate 3 distractors + correct English.

Distractors sampled from other cards, prefer same part-of-speech.

Immediate feedback: show correct option and update stats.

Fill-in:

User types English.

Exact match or fuzzy matching: normalize case, trim, allow minor typos (Levenshtein threshold set via settings).

If wrong, show correct answer after user tries twice (configurable).

Accessibility

All actions reachable via keyboard.

Semantic HTML (buttons, headings).

ARIA labels for flip, result buttons.

High-contrast theme available.

7. Algorithms & Logic
Shuffling & Ordering

Default: Fisher–Yates shuffle when session starts.

Optionally: keep last session order.

Wrong / Redo

Two-level approach:

sessionWrongSet — temporary list for current session (resets on page close unless persisted).

wrongQueue persisted in AppState (localStorage) — accumulates cards the user marked wrong; used by Redo mode.

Spaced repetition (optional extension)

Simple SM-2 integration later: store easiness, interval, repetitions per CardStats, calculate next review date. (Spec includes extension notes.)

Fuzzy matching (Fill-in)

Normalize string: lowercase, remove punctuation, collapse accents (optional), trim.

Levenshtein distance ratio ≤ tolerance → accept.

8. Persistence & Migration

Use a single flashcards:v1 key with AppState.

On app startup: load key; if absent, create defaults (starter deck).

Provide migration function for future versions (v2) — detect old key and transform.

9. Example API (for later extension)

GET /decks → list decks

GET /decks/:id → deck data

POST /decks → create/import deck

PATCH /stats → batch update card stats

GET /user/progress → (requires auth if accounts)

(MVP does not implement these, but data model maps directly to them.)

10. Project Structure (suggested)
/src
  /components
    CardView.tsx
    ResultButtons.tsx
    ProgressBar.tsx
    QuizMultipleChoice.tsx
    QuizFillIn.tsx
  /hooks
    useLocalStorage.ts
    useDeck.ts
    useStats.ts
  /pages
    Home.tsx
    Study.tsx
    Redo.tsx
    Quiz.tsx
    Stats.tsx
    DeckManager.tsx
    Settings.tsx
  /utils
    fuzzy.ts
    shuffle.ts
    csvParser.ts
  /types
    index.ts
  main.tsx
  App.tsx

11. Example TypeScript utility snippets
Shuffle (Fisher–Yates)
export function shuffle<T>(arr: T[]): T[] {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

Local storage hook (simple)
function useLocalStorage<T>(key: string, initial: T) {
  const [state, setState] = useState<T>(() => {
    const raw = localStorage.getItem(key);
    return raw ? JSON.parse(raw) as T : initial;
  });
  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(state));
  }, [key, state]);
  return [state, setState] as const;
}

12. Acceptance criteria (MVP)

 App loads with a starter deck when no data present.

 User can view a Spanish word, flip it, and see the English translation.

 After flip, Wrong / Right buttons update the persisted card stats.

 Wrong cards are added to wrongQueue persisted in localStorage.

 Redo mode shows only cards from wrongQueue.

 Multiple choice and Fill-in quizzes work and update stats.

 Stats page shows totals: studied, correct, incorrect, and accuracy %.

 Import/export of deck JSON works and validates schema.

 Keyboard shortcuts for flip and mark right/wrong work.

 App is responsive and basic a11y requirements met.

13. Example JSON deck format (import/export)
{
  "id": "deck-001",
  "name": "Starter Spanish - 200 words",
  "description": "Basic nouns and verbs",
  "createdAt": "2025-09-16T00:00:00Z",
  "cards": [
    {
      "id": "c1",
      "spanish": "libro",
      "english": "book",
      "partOfSpeech": "noun",
      "gender": "masculine",
      "example": { "es": "Este es mi libro.", "en": "This is my book." },
      "phonetic": "ˈliβɾo",
      "createdAt": "2025-09-16T00:00:00Z"
    }
  ]
}

14. Testing checklist

Unit tests:

shuffle() returns a permutation containing same items.

fuzzyMatch() accepts close answers and rejects far ones.

stats update increments correct/incorrect as expected.

persistence writes & reads flashcards:v1.

Integration tests (playwright / cypress minimal):

Study flow: flip → mark wrong → check wrongQueue persists.

Redo flow: only wrong cards appear.

Quiz flow: multiple choice selection updates stats.

15. Roadmap / Next steps (post-MVP)

Add simple JSON API + authentication for syncing (optional).

Implement spaced repetition (SM-2) and review scheduling.

Add audio generation or TTS (Web Speech API).

Add public deck sharing and search.

Analytics dashboard and exportable progress CSV.

Mobile PWA installability and background sync.

16. Implementation tips & beginner-friendly guidance

Start with the simplest study screen and localStorage hook — you’ll see results quickly.

Build small: one component at a time; confirm it in the browser before moving on.

Keep types in src/types.ts — they make refactors safe.

Use useReducer for managing study session state (shuffle order, current index, session wrong set).

Avoid heavy UI libraries; plain CSS or Tailwind keeps things fast and learnable.

17. Acceptance test scenarios (examples you can run manually)

New user: load app → starter deck appears → study first card → flip (Space) → press V for right → stats show studied=1, correct=1.

Mark wrong then redo: mark 3 cards wrong → reload page → choose Redo → verify only those 3 show.

Quiz fill-in: type nearly-correct answer with one typo → accepted if within tolerance → stats updated as correct.

Import deck: upload JSON deck → deck appears in Deck Manager → study deck.

18. Open design decisions (you can change later)

Remove card from wrongQueue automatically on one correct answer, or require manual clear? (MVP: remove after one correct to keep UX simple.)

Fuzzy matching tolerance default: 0.8 similarity (tune after testing).

Default session size: full deck vs. limited session count (make configurable).

19. Deliverables I can produce next (pick one)

A) Detailed component scaffold (TSX files skeleton + basic CSS/Tailwind classes).

B) Starter repo README & commands (Vite + React + TypeScript setup + run/test scripts).

C) Implement Study screen code (complete CardView, flipping, Wrong/Right, localStorage).