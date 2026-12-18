# Business Requirements

TITLE: Development of a Web and Android-based Mastery-Based Study and Practice App using React, Capacitor, and Supabase for DOST Scholarship and JLSS Examinees
TEAM: Verifai

## Requirements

```
# Requirements Determination

## User Requirements
1. The users can sign up, sign in, and sign out securely using Google Sign-In.
2. Administrators will be able to manage user accounts and their assigned roles.
3. The users can complete onboarding and a rapid diagnostic to generate a personalized study calendar.
3.1. The app will adjust the study calendar when a user misses scheduled study days.
4. The users can practice DOST-style multiple-choice questions with progressive hints and worked solutions.
4.1. The users can flag inaccurate or broken questions for content reviewer inspection.
5. The users can take timed subtopic quizzes and mock exams to measure mastery and diagnose errors.
6. The app will schedule missed questions and decaying subtopics into a spaced-repetition review queue.
7. The users can run a Pomodoro focus timer and track daily study streaks.
8. Content reviewers will be able to inspect, edit, approve, or reject drafted questions and flagged items.
9. Administrators will be able to trigger AI question generation batches and manage curriculum settings.
10. The users can download offline practice packs and export or delete their personal account data.
---
-1. The app will work offline on Android and Web and synchronize attempt logs idempotently upon reconnection.
-2. The app will enforce Data Privacy Act (RA 10173) safeguards, keeping student answer logs private from reviewers and administrators.
-3. The app will render all mathematical and chemical formulas cleanly using KaTeX and enforce no-calculator arithmetic constraints.
-4. The app will calculate daily streak boundaries strictly in Asia/Manila time (UTC+8).
-5. The app will maintain a consistent, responsive interface across Web and Android with a permanent DOST-SEI independence disclaimer.
-6. The app will offer optional supporter mock exam packs in post-MVP releases.
-7. The app will support State University and College (SUC) cohort licensing in post-MVP releases.

## Functional Requirements
1. Authentication: The system shall allow the users to sign up, sign in, and sign out with Google OAuth 2.0 via Supabase Auth.
1. Public Preview: The system shall allow the users to browse the curriculum map and try a five-item unpersisted preview set before signing in.
2. User Management: The system shall allow the users to manage accounts, assign roles, and deactivate access as administrators.
3. Onboarding and Diagnostic: The system shall allow the users to select their scholarship track, major, exam date, study window, and baseline diagnostic.
3. Phase Calendar: The system shall allow the users to view a four-phase study schedule with daily intensity tiers.
3.1. Slip Recovery: The system shall allow the users to automatically append recap blocks, recompress missed days, or activate burnout mode.
4. Topic Practice: The system shall allow the users to solve four-option multiple-choice questions with progressive hints and worked rationales.
4.1. Question Flagging: The system shall allow the users to report wrong answers, typos, or ambiguous questions for auto-quarantine after three reports.
5. Subtopic Quizzes and Mastery: The system shall allow the users to take ten-item timed quizzes and track five-tier mastery and weak spots.
5. Mock Exams and Diagnostics: The system shall allow the users to complete timed full or mini mock exams and view domain and error breakdowns.
6. Spaced Repetition Queue: The system shall allow the users to review missed and decaying items on a fixed-interval ladder.
7. Pomodoro Timer and Streaks: The system shall allow the users to run preset focus timers, earn mastery points, and maintain streaks with freezes.
8. Content Review Queue: The system shall allow the users to test, edit, approve, reject, or unpublish questions as content reviewers.
9. AI Batch Generation: The system shall allow the users to generate validated draft question batches and configure exam settings as administrators.
10. Offline Packs and Data Rights: The system shall allow the users to download subtopic bundles for offline study, export data as JSON, and delete accounts.
```
