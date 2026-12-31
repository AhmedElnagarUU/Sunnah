# Sunnah: Product Requirements Document (PRD)

| | |
|---|---|
| **Version** | 0.1 (draft for owner review) |
| **Date** | 2026-12-31 |
| **Scope** | Release 1: الأذكار (Adhkar) |
| **Next documents** | SRS, Test Plan, Release Checklist |

Decisions are marked **[Confirmed]** when the owner stated them and **[Proposed]** when they are suggestions awaiting approval. Unmarked requirements are proposed.

## 1. Vision

Help people who are new to Islam, or thinking about entering it, to understand and practise it one small step at a time, starting with the daily remembrance of Allah (الأذكار).

- **[Confirmed]** Free, as صدقة جارية (ongoing charity).
- **[Confirmed]** Mobile first, delivered as a PWA that also works on desktop web.
- **[Confirmed]** Arabic and English at launch, with more languages later.
- **[Confirmed]** Adhkar is the first module. Islamic concepts and Quran explanation follow.
- **[Proposed]** No ads and no sale of user data.

## 2. Problem

Many adhkar apps assume the user already reads Arabic, knows the terms and knows when each dhikr is said. A newcomer needs answers to basic questions:

- What is this, and why do Muslims say it?
- How do I pronounce it if I cannot read Arabic?
- What does it mean?
- When do I say it, and how many times?
- Where does it come from, and can I trust it?

## 3. Users

**[Confirmed]** The primary users are new Muslims and people interested in Islam.

| User | Situation | Main need |
|---|---|---|
| **New Muslim** | Has begun practising; may not read Arabic | A small daily routine with pronunciation and meaning |
| **Interested in Islam** | Not Muslim; exploring | Plain, welcoming explanations with no pressure or assumed knowledge |
| **Arabic speaker** (secondary) | Reads Arabic; wants daily adhkar | Fast, clear reading with a counter |

## 4. Release 1 scope

**Must** = needed for launch. **Should** = included if it does not delay launch.

| ID | Requirement | Priority |
|---|---|---|
| PR-01 | Browse adhkar by category: morning, evening, after prayer, sleep, waking | Must |
| PR-02 | Each dhikr shows Arabic text with full tashkeel, transliteration, and meaning | Must |
| PR-03 | Each dhikr shows when to say it, how many times, its source and the hadith grade where applicable | Must |
| PR-04 | Each dhikr has a short, plain explanation for a beginner | Must |
| PR-05 | A "Start here" page explains what dhikr is and offers a short beginner set | Must |
| PR-06 | A large tap counter tracks repetitions and shows completion | Must |
| PR-07 | Arabic (right to left) and English (left to right) interfaces, switchable at any time | Must |
| PR-08 | Adding a language needs only new translation content, not code changes | Must |
| PR-09 | Installable, and previously loaded adhkar are readable offline | Must |
| PR-10 | Adjustable text size; transliteration and meaning can be hidden | Must |
| PR-11 | No account; favourites, settings and progress stay on the device | Must |
| PR-12 | Users can report a content mistake | Must |
| PR-13 | Save favourites | Should |
| PR-14 | Search by Arabic, transliteration or meaning | Should |
| PR-15 | Light and dark themes | Should |
| PR-16 | Human-recorded audio for each dhikr, starting with the beginner set | Should |

Audio is especially valuable to this audience because transliteration only approximates Arabic sounds. If a reciter is available, PR-16 should become a Must.

### Not in Release 1

- Quran module and Islamic concepts library
- Accounts and syncing between devices
- Reminders: these need a push server, and on iPhone work only after the PWA is installed
- Prayer times and qibla
- AI-generated religious content or answers
- Fatwas or personal religious rulings
- App Store and Google Play versions

## 5. Main user journey

1. Opens the site on a phone and chooses Arabic or English.
2. Sees "Start here" and the category for the current time of day.
3. Opens a dhikr, then reads its text, pronunciation and meaning.
4. Taps the counter until the repetitions are complete, then moves to the next.
5. Returns the next day, online or offline.

## 6. Content policy

Content accuracy is the most important quality in this product.

1. Every dhikr has a specific reference: Quran surah and ayah, or hadith collection and number.
2. Hadith grades name the scholar or work that gave the grade.
3. Quran text is copied exactly from a verified digital source and never retyped.
4. A named, qualified reviewer approves the Arabic, translation, transliteration and explanation before publication.
5. Unreviewed content cannot appear in the live app.
6. Where recognised scholars differ, the app says so neutrally or omits the item.
7. Permission or a suitable licence is recorded for every text, translation and audio file.
8. Reported mistakes are acknowledged within 2 days; a confirmed error in religious text is corrected or hidden within 24 hours.

**Candidate source [Proposed]:** *Hisn al-Muslim* (حصن المسلم), as a starting reference for selection. Its licensing and individual references must be checked before use.

## 7. Experience principles

- One-handed use on a small phone, with large tap targets
- Arabic text is prominent and never cut off or crowded
- Every Islamic term is explained at first use
- Welcoming tone: no guilt, pressure or public streaks
- Accessible to WCAG 2.2 level AA

## 8. Success measures

Targets are proposed and should be adjusted after a pilot.

| Measure | Target |
|---|---|
| Published adhkar with a source and recorded review | 100% |
| Known errors in religious text at launch | 0 |
| Pilot newcomers who complete a dhikr without help | At least 8 of 10 |
| Pilot newcomers who can explain in their own words what it means | At least 8 of 10 |
| Main content visible on a mid-range phone over 4G | Within 2.5 seconds |

Any analytics must be anonymous. Religious interest is sensitive, so individuals' reading must not be tracked.

## 9. Risks

| Risk | Response |
|---|---|
| Error in religious text | Verified sources, qualified review, reporting and rapid correction |
| No reviewer available | Launch is blocked; begin with a small set to reduce the workload |
| Copyright on translations or audio | Confirm permission before entering content |
| Mispronunciation from transliteration | Explain its limits and prioritise audio |
| Browser clears local data | Explain this, encourage installation, and keep the data non-essential |
| Scope grows into the full app | Quran and concepts wait until Release 1 is stable |

## 10. Roadmap

| Release | Focus |
|---|---|
| **1** | Adhkar |
| **2** | Islamic concepts for newcomers, plus remaining audio |
| **3** | Quran text, translation and short tafsir |
| **Later** | More languages, reminders, app stores |

The order of Releases 2 and 3 is **[Proposed]**.

## 11. Open decisions

| # | Decision | Owner's answer |
|---|---|---|
| 1 | Who is the qualified religious reviewer? **Blocks launch** | |
| 2 | Is *Hisn al-Muslim* acceptable as the starting reference? | |
| 3 | Is there a reciter for the audio? | |
| 4 | Are the five categories in PR-01 right for launch? | |
| 5 | Is there a target launch date? | |
| 6 | Who will build and maintain the app? | |
