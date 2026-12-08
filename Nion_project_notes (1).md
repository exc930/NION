# Nion — project notes (as of Nov 19, 2026)

## What Nion is
- An iPhone study app (a web app you add to the home screen).
- Lives in the GitHub repo **exc930/NION** → website **https://exc930.github.io/NION/**
- **How updates go in:** Claude sends `Nion_web_layout.zip`. Open the zip in the Files app, then upload the files **inside** it to **exc930/NION** (Add file → Upload files → Commit changes). Never upload the .zip itself. Double-check it's the NION repo (files once went to the wrong repo by mistake).
- Files in the repo root: `index.html`, `sw.js`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` (plus `manifest.webmanifest`, which hasn't changed).
- Every update bumps the version inside `sw.js` (current: **md-2026-11-19-27**) so phones pick up the change.

## IMPORTANT for any chat that changes Nion
- **Always start from the newest files on GitHub** (exc930/NION, main branch), never from an older copy saved in a chat. Nion is worked on in several chats; building from an old copy wipes out work done elsewhere. (On Dec 4 a zip built from a Nov 19 copy replaced the Nov 27 version, undoing the game look and the theme-unlock challenges. It was fixed on Dec 5 by rebuilding on the Nov 27 files.)
- Before sending a zip, check that the new index.html still contains the latest features (bottom tab bar, theme unlock challenges, etc.).
- Current version after the Dec 5 fix: **md-2026-12-05-57** (the Nov 27 version + the Dec 4 question-style changes).
- Dec 7 zip: **md-2026-12-07-58** = md-2026-12-05-57 + ATI subject + Hint fix + new users start with all subjects archived.
- Dec 7 second zip: **md-2026-12-07-60** (59 was replaced) = md-2026-12-07-58 (on GitHub) + these look changes:
  - Bottom tab bar sits lower, just above the iPhone's home line (all themes).
  - Rainy Night: no flat band under the status bar at the top of Home; the dark strip fades into the room like after scrolling.
  - Rainy Night window cat: the user's own brown tabby drawing (7 poses, fluffy ringed tail), whiskers removed, tail at its original speed (a slower tail was tried and undone).
  - Rainy Night black cat on the bed: yellow eyes, inner ear darker mid grey.

## ATI subject (Dec 7, 2026; uploaded to GitHub as md-2026-12-07-58)
- New library subject **ATI** (`ati.json`, id `ati`, auto-installs on every copy of Nion). Success Skills was removed at the user's request.
- **Nursing Math Basics** (from the user's ATI screenshots and example questions; the user's questions are kept word for word, each with 2 new-number versions):
  - Medication administration & client teaching (10 rights, teaching domains, IV-fluid step order)
  - Fractions, Decimals (typed only)
  - Calculation methods (Desired ÷ Have × Quantity, ratio-proportion, ATI rounding rules: under 1 → hundredth, over 1 → tenth; practice drug labels drawn by Claude: `ati-label-furosemide.png`, `ati-label-amoxicillin.png`)
  - Measurement conversions (fraction/decimal/percent/ratio; percents typed as just the number or with %, ratios with a colon)
  - Metric & time conversions (metric prefixes, household measures, length, weight, °F/°C, 24-hour time)
- **Medical Terminology** (ATI deck version 2, Dec 7): rebuilt from the user's ATI material (182 questions), replacing the 30 placeholders:
  - Safe abbreviations & tall man lettering (Joint Commission "Do Not Use" list, ISMP error-prone abbreviations, tall man pairs)
  - Word parts & roots, Prefixes, Suffixes, Medication abbreviations (every part from the user's tables: multiple choice, a reverse version, then typed)
  - The user's own quiz questions are word for word; in the MSO₄ question the stem shows "> 6" so ATI's rationale makes sense.
- **Medical Terminology word lists** (group added Dec 7, still deck version 2): every other entry from the user's ATI lists (Word Roots, Prefixes, Suffixes, Abbreviations and Their Meanings PDFs), about 1,000 questions in 7 topics (roots A–L, M–Z, more prefixes, more suffixes, abbreviations A–F, G–O, P–Z). Entries already taught in the Medical Terminology topics are skipped. Error-prone ones (U, IU, hs, D/C, SC/SQ, MS) carry a safety note. 13 more of the user's ATI questions were added to the Medical Terminology topics. Whole ATI subject: 1,353 questions.
- **Medical Terminology practice topics** (ATI deck version 3, Dec 8): 294 more questions in 8 "Practice:" topics (Do Not Use & error-prone, root words, prefixes for degree / size / position, suffixes for condition of / pertaining to / diagnoses & procedures). They are the "Weak spot study" matching + multiple-choice sets and the "Med term practice" order-checking and multiple-choice questions, all from the user's ATI tables, with a reason for every wrong choice. Whole ATI subject: 1,647 questions.
- **Anatomy & Physiology**: original questions (30) until the user sends ATI material.
- App fix in the same update: the Hint on typed math questions showed "Starts with "" · 0 letters"; it now shows the question's own tip.
- **New users start with every subject archived** (Dec 7): the first time a copy of Nion opens, all library subjects are installed but archived; Home shows "Archived" and the user taps Unarchive on the ones they want. Existing copies aren't affected (new library subjects like ATI still appear for them). A brand-new copy's all-archived list never overrides an existing account's subject list when it signs in.
- Builder scripts (Claude's workspace): ati_build → ati_fix → ati_math → ati_calc → ati_conv → ati_metric.

## Rules
- Never use or repeat the school (Cengage) username/password; never log in as the user.
- The API key and passcode are never put in backups, never synced, never copied.
- Never ask for or accept the Supabase database password or any "secret" / `sb_secret_` / service_role key.
- Always show previews and examples (pictures) before building or packaging anything; go through ideas one by one for approval.
- Keep explanations simple; keep uploads the same simple way (no extra folders).

## Question-writing rules (from Dec 4, 2026, for any study material the user provides)
These apply both when Claude writes questions from the user's material in chat and to the questions Nion's own question maker writes.
- **Multiple choice = NCLEX style.**
  - **Clinical scenarios:** set up a patient situation with the details that matter (labs, vital signs, medications, symptoms) and ask the student to spot what matters most: the BEST, FIRST, PRIORITY, SAFEST or MOST APPROPRIATE action, response or explanation.
  - **Plausible distractors:** every choice looks reasonable at first glance, so the question tests picking the priority or safest action, not just any good action. There's no obviously wrong answer, only one BEST answer.
  - **Ideal safe practice:** answers follow standard, safe nursing practice and clinical reasoning frameworks: ABCs (airway, breathing, circulation), Maslow (physiological and safety needs first), assessment before action, patient safety, therapeutic communication (no false reassurance, no "why" questions), scope of practice.
  - **Rationales:** explain why the best answer is best, and why each other choice is reasonable but not the best.
  - Never "All/None of the above".
- **Medical terminology:** multiple choice first, then typed in from memory (the student types the term).
- **Math and calculations** (dosages, conversions, drip rates, BMI, intake and output): **typed in only**, never multiple choice. Accept equivalent forms (70, 70 kg, 70.0).
- Questions copied from a quiz or worksheet the user uploads keep their exact wording and choices; the BEST answer is picked by the same priorities when no key is given.
- For subjects that aren't health care (like FCLE), use the same best-answer style with a realistic situation.
- Example of the style: the 100-question "Health Care Practice Quiz" PDF the user shared on Dec 4.

## Current version (md-2026-12-04-29) includes
- **Question style (Dec 4):** Nion's question maker writes NCLEX-style multiple choice, medical terms as multiple choice then typed, and math typed only (see "Question-writing rules" above). Existing subjects didn't change.

## Earlier in this version line (md-2026-11-19-27)
- New **app icon:** a thin green heartbeat line that draws an "N", on a dark green monitor grid, with a glowing dot at the end (no "72").
- **Sync across devices with login** (email + password) built in. See "Accounts and sync" below.
- **Exam dates:** set a date on a subject's page → countdown, calendar badge, "aim for about X questions a day"; amber in the last 3 days; home cards show "Exam in X days".
- **Weak spots:** button on each subject's page; goes through your most-missed questions (up to 40), worst first; a question drops off once mastered.
- **Read aloud:** speaker button on each question + "Hear the answer" after answering (phone's built-in voice, works offline). Switch: Settings → Sound and reminders → "Read aloud buttons".
- **Theme pictures** in Settings (grid, 3 across, check mark on the current theme).
- **Monthly backup reminder:** after 28 days without a backup, a red dot on the Settings button + red note under Backup and restore. Not shown when sync is set up.
- **Clean-up:** removed 6 unused leftover fonts (~440 KB smaller); all 9 themes checked and look the same.
- **Fix:** Ocean question text was white on the map paper; now dark ink.
- **Anubis is switched off** (`ANUBIS_AWAY = true`).

## Themes (9)
- **Midnight Woods** — the original; left as is.
- **Ocean → "Shipwreck treasure"** — teal water, light rays, fish, bubbles, sunken ship, glowing treasure chest, kelp; NION in gold pirate lettering over a compass with anchors; subject cards on old map paper with rope edges, red wax seal, dashed trail to an X for progress. Fonts: Pirata One + Alegreya. Settings icon: brass ship's wheel.
- **Forest → "Fairy treehouse," rustic version 1** — weathered boards with nails, NION burned into a rope-hung sign on a branch, moss, glowing mushrooms, tree-ring icons, a growing vine (with a cream flower) as the progress bar, moss-green buttons, a treehouse on computer screens. Fonts: Rye + Andika. (A "more rustic" version 2 was tried and rejected.)
- **Violet → "Crystal cave"**.
- **Cozy Café** — rainy window + chalkboard on phones; the coffee cup above NION was removed (the Settings button is already a cup).
- **Retro Arcade, Notebook, Deep Space** (rocket Settings icon), **Medical** (spinning pill; DNA/molecules reach the top of the screen).
- Each theme has its own Settings icon. Top-of-screen blur fixes are done for all themes.

## Accounts and sync (Supabase)
- Free Supabase project, created Nov 19.
  - Project URL: `https://dgzlfetjxfgioepxynyi.supabase.co`
  - Publishable key (safe to be public, it's already in the app): `sb_publishable_CC-CUUPuXJx6mpVar2_miQ_ZlG7eLGt`
- Setup text was run in the SQL Editor ("Success. No rows returned"): two tables, `nion_sync` and `nion_packs`, with row-level security so each account sees only its own data.
- Recommended: Supabase → Authentication → turn off **Confirm email** (otherwise the confirmation link opens a broken "localhost" page, though the account still gets confirmed).
- Account created: **exc930@gmail.com** (keep the password in your Notes/Passwords; never share it).
- **How it works:** Settings → Sync across devices → Create account (first time) or Sign in. Signing in copies what's in that copy of Nion up to the account and merges (merging only adds, never wipes). Every device signed in sees the same subjects, progress, streaks, exam dates and settings.
- **Watch out:** whoever creates an account or signs in uploads what's in *that* copy of Nion. Everyone should sign up on their own device.
- Tested on Nov 19 with a stand-in server and two pretend phones (worked). Claude's workspace can't reach Supabase directly, so the real test is on the phone.

## Backups
- Settings → Data and setup → Backup and restore → **Save a backup** → Save to Files (iCloud Drive). Restore: **Open a backup file**.
- A backup copies everything in the copy of Nion it's made from (progress, streaks, quizzes, name, theme, exam dates, subjects, questions) except the API key and passcode.
- **Key lesson:** on iPhone, the home-screen app, Safari, and each bookmark are **separate copies with separate data**. Removing the home-screen icon deletes that copy's data (this is how progress was lost when the icon was changed before).

## Progress recovery (in progress, Nov 19)
- The home-screen app and the backup made at 4:39 PM were **empty** (that copy had just been set up); the account was created from that empty copy.
- The **bookmarked version** on the phone still has the real progress. Plan:
  1. In the bookmarked version: Save a backup (send it to Claude to check that progress is in it).
  2. In the bookmarked version: Settings → Sync across devices → **Sign in** (exc930@gmail.com).
  3. In the home-screen app: Settings → Sync across devices → **Sync now**.
  - Plan B: in the home-screen app, **Open a backup file** with the backup from step 1, then Sync now.
- Reverting GitHub won't bring progress back (GitHub only holds the app, not anyone's progress).

## Ideas list (from the "make it better" review)
- Done: #2 Exam dates, #3 Weak spots, #4 Read aloud (+ switch), #10 Theme pictures, #11 Backup reminder (monthly red dot), #12 Clean-up.
- **Skipped for now** (test versions kept, can come back): #1 Today card (reviews due across all subjects + "Up next" button), #7 Search all questions, #8 Swipe between questions + vibration on answers, #9 Reduce motion switch.
- Dropped (already mostly in the app): #5 Pick up where you left off, #6 Quiz preset buttons.
- Already in the app before: spaced repetition in each subject's Study, typed/ordering/matching questions, text size setting, in-app study reminder.
- Not possible on GitHub Pages: scheduled push notifications.

## Anubis (the cat character)
- "Anubis Fix 1" (walk, turn, sit from the user's sheet) is saved but **not** in the app; Anubis is off and may not come back.
- The saved Anubis copy has been kept updated with every change, in case.

## Earlier work (before Nov 18–19)
- HSC003 Final Exam Review PDF (Q&A + why), NotebookLM study guide (PDF), Profile replaced by "Your progress" + "Your name", archive-button overlap fix, Arcade/Space top-gap fix.
