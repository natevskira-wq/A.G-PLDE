PLDE: Personal Learning & Drill Engine (v12)

"Learning is not a talent, it is a procedure."

PLDE turns anything you want to learn into short recall drills: a language, a job skill,
facts, a method. You build learning paths, split them into branches (skills), and the
app drills you with active recall and growing review gaps.

Architect: Abd-Alrahman Gamal (A.G)
Current version: v12 (Learning Paths + AI lesson maker)


THE METHOD (Learn How to Learn)
--------------------------------
The app is built around the 10-step method taught in the "Learn How to Learn" lessons:

 1. Define the outcome     -> every path starts with "I know it when I can ___"
 2. Map it, find key parts -> branches; the AI teaches the 20% that explains 80% first
 3. Pick few sources       -> paste 2-3 sources; the AI builds lessons only from them
 4. Do it early and badly  -> a first lesson can be ready minutes after creating a path
 5. Test yourself          -> reviews are recall only: no rereading, mixed order
 6. Drill basics clean     -> the next lesson in a branch unlocks at 90%
 7. Get corrected / teach  -> record yourself on first look and compare with the model
 8. Protect your peak hour -> due reviews come before new lessons (study-hour reminder: planned)
 9. Track it               -> progress, mastered count and review levels per branch
                              (weekly log: planned)
10. Keep a reason          -> every path keeps your target date and your "why"


FEATURES
--------
Learning paths
- A path holds your outcome, target date and reason, and contains branches.
- Branches never block each other; lessons only unlock in order inside a branch.
- Share a branch (a skill) with a link (#branch=CODE). The same skill can serve
  different goals, so whoever opens the link adds the branch and its lessons to one
  of their own paths, with their own progress. Inside a path: Add from link.
- Library: public paths (no owner) visible to everyone.
- Path tree: a quiet symbol, not a reward. A dotted outline shows the tree you
  planned (it grows as you add lessons); the solid tree is what you have grown
  (it grows with every mastered lesson and never shrinks when you add more). Its
  leaves pale when reviews are due, and its soil dries when you skip practice.
  No points, streaks or badges: learning the skill is the reward.

Drills (per lesson)
- Phases: Imprint, Recognition, Listening, Reorder, Production, Timed recall,
  Cumulative review and Final boss. Each phase can be switched off per lesson.
- Imprint has a recorder: record yourself, replay, compare with the model audio.
  Recordings stay in memory only.
- Text, image, video or audio prompts. With text hidden and no uploaded audio,
  the built-in browser voice reads the prompt (text-to-speech fallback).
- Voice answers with adjustable strictness (0.1 forgiving to 1.0 exact).
  Typed answers are checked exactly.

Reviews (spaced repetition)
- Mastered lessons come back after 1, 3, 7, 14 and 30 days.
- A review is recall only. Items missed last time come first. A miss shows the
  answer and the item returns at the end of the round.
- Passing a due review at 90%+ grows the gap; below 90% shrinks it.

Lesson maker
- Sources: paste text, or add files: PDFs (choose the pages to send), photos of
  pages (shrunk on the device) and text files. Claude reads them directly.
- Create with AI: topic, optional sources, lesson kind (knowledge or language),
  style (Standard, Listening, Picture) and number of items.
- Edit with AI: say what to change; untouched items stay as they are.
- Edit any saved lesson by hand or with AI.
- Lesson settings with presets: Standard, Listening, Picture, plus every option
  (text, notes, phonetics, auto-play, phases, shuffle, review shuffle, strictness).
- Media per item: prompt image, prompt audio, prompt video, answer audio.


ARCHITECTURE
------------
Frontend: one file, index.html (vanilla HTML/JS), hosted on GitHub Pages.
Backend:  Supabase (Postgres, Storage, Edge Functions).
AI:       Claude via the Supabase Edge Function supabase/functions/generate-lesson.
Voice:    Web Speech API (speech recognition + text-to-speech) with a Korean
          Jamo matcher for fuzzy voice matching.

Tables
- user_profiles  access_code, role, device_1, device_2, progress (jsonb)
                 progress.lessons[lesson_id] = { score, lastPlayed, srsLevel, missed }
- paths          owner_code (null = library), title, outcome, target_date, reason
- branches       path_id, title, position, share_code, source_branch_id
- lessons        branch_id, owner_code, title, sequence, content (jsonb: meta + links)
- ai_generations usage log for the AI (private; only the Edge Function can read it)

Storage
- Public bucket "media" for uploaded images, audio and video.


SETUP
-----
1. Supabase: create the tables above (see the migrations in the Supabase project)
   and the public "media" bucket.
2. Edge Function: deploy supabase/functions/generate-lesson.
3. Secrets (Supabase > Edge Functions > Secrets):
   - A Claude API key. Name it ANTHROPIC_API_KEY, or any name: the function finds a
     secret whose value starts with "sk-ant-".
   - Optional: AI_DAILY_LIMIT (AI requests per access code per 24 hours, default 20).
4. Host index.html (GitHub Pages serves it from the main branch).

Access is by access code (max 2 devices per code). Codes live in user_profiles.


© 2026 Abd-Alrahman Gamal.
Language Engineer & Architect.
