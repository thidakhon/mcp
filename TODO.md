Flashcards App — Master TODO List
🚩 1. Project Setup

 🛠️ Create new Vite + React + TypeScript project

 🧹 Clean boilerplate files (App.tsx, CSS)

 🎨 Add Tailwind CSS (or plain CSS if preferred)

 📂 Create src/types.ts with Card, Deck, AppState types

🚩 2. Data & Storage

 💾 Add useLocalStorage hook

 📄 Create starter JSON deck (5–10 Spanish words)

 🔑 On load: check localStorage → insert starter deck if empty

🚩 3. Study Mode (Core Feature 🎴)

 🃏 CardView component: front = Spanish, back = English

 🔄 Add flip logic (useState<boolean>)

 ⬅️➡️ Add Wrong / Right buttons

 📊 Update stats + wrongQueue on button press

 ⌨️ Keyboard shortcuts: Space = flip, X = wrong, V = right

🚩 4. Redo Mode 🔁

 📋 Create Redo page

 🔁 Show only cards from wrongQueue

 🧹 Remove from wrongQueue after marking Right

🚩 5. Quiz/Test Mode 📝

 🗂️ Add Quiz page with mode selector (MCQ / Fill-in)

 ❓ Multiple Choice:

 🎯 Pick 1 correct + 3 distractors

 🎨 Highlight correct / wrong after answer

 ⌨️ Fill-in-the-blank:

 🖊️ Input box for English

 🔍 Fuzzy match helper (fuzzy.ts)

 📢 Show correct answer after wrong attempt

 📊 Update stats for quiz answers

🚩 6. Statistics Page 📊

 🧮 Show totals: studied, correct, incorrect, accuracy %

 📑 Show per-card stats in a table

 🔄 Add reset stats button

🚩 7. Deck Manager 📥

 📤 Import deck (JSON upload + validate schema)

 📥 Export deck (download JSON)

 🗑️ Delete deck option

 ➕ Add card manually (form)

🚩 8. Settings ⚙️

 🌗 Theme toggle (light/dark)

 🎚️ Fuzzy match tolerance slider

 ⌨️ Enable/disable keyboard shortcuts

🚩 9. Extras (Polish ✨)

 🔊 Audio playback (Web Speech API or file)

 🎬 Flip animations + feedback (green = right, red = wrong)

 📱 Make app installable as PWA

 ⏳ Add spaced repetition (SM-2 algorithm)

🚩 10. Testing 🧪

 🔄 Unit test shuffle()

 🔍 Unit test fuzzy match

 💾 Test localStorage persistence

 🧭 Integration test: study flow (wrong → redo works)

 📝 Integration test: quiz updates stats correctly