# Use Case Model

TITLE: Development of a Web and Android-based Mastery-Based Study and Practice App using React, Capacitor, and Supabase for DOST Scholarship and JLSS Examinees
TEAM: Verifai

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate user: Sign in or sign out using Google OAuth 2.0 via Supabase Auth
    a. Browse public preview
    b. Show authentication error
B. Manage user accounts: View accounts, assign roles, and deactivate access
C. Configure study plan: Set track, major, exam date, and daily study window
    c. Run diagnostic assessment
    d. Recover missed study days
D. Practice topic questions: Solve four-option DOST questions with worked rationales
    e. View progressive hints
    f. Flag inaccurate question
E. Take quizzes and mock exams: Complete timed assessments and track mastery tiers
    g. View diagnostic report
F. Review spaced-repetition queue: Resurface missed and decaying items on fixed intervals
G. Track focus and streaks: Run Pomodoro sessions and maintain daily study streaks
H. Review question drafts: Inspect, edit, approve, reject, or unpublish items
I. Generate AI question batches: Request draft batches by domain, subtopic, and difficulty
    h. Validate generated drafts
J. Manage offline packs and data: Download subtopic packs, export JSON, or delete account
    i. Export account data
    j. Delete account

## Actors
1. Guest
2. Student
3. Content Reviewer
4. Administrator
5. System Administrator
6. Google OAuth Service
7. Gemini AI Service

## Generalizations

## Communications
1 -> a
2 -> {A, C, D, E, F, G, J}
3 -> {A, H}
4 -> {A, I}
5 -> {A, B}
A <- 6
I <- 7

## Relationships
a <- A
b <- A
C -> c
d <- C
e <- D
f <- D
E -> g
I -> h
i <- J
j <- J

## Specifications
A:
- pre-condition: The user has an active Google account.
- post-condition: The user session is established and the dashboard loads.
- exception: If Google authentication fails, then show an error message on the sign-in page.
B:
- pre-condition: The system administrator is signed in with elevated privileges.
- post-condition: The target account role or activation status is updated.
- exception: If the target account does not exist, then show a not-found notice on the admin panel.
C:
- pre-condition: The student is signed in for the first time or editing their plan.
- post-condition: A four-phase adaptive study calendar is generated and saved.
- exception: If the selected exam date is in the past, then show a validation warning on the onboarding form.
D:
- pre-condition: The student selects an available subtopic in one of the four DOST domains.
- post-condition: The attempt is scored and worked rationales are displayed.
- exception: If the question fails to load from local or remote storage, then show a retry prompt on the practice screen.
E:
- pre-condition: The student is signed in and starts a subtopic quiz or mock exam.
- post-condition: The assessment is graded, mastery tiers update, and a diagnostic report appears.
- exception: If the exam timer expires before submission, then submit all answered items automatically on the exam screen.
F:
- pre-condition: The student has missed items or decaying subtopics due for review.
- post-condition: Reviewed items advance or reset along the spaced-repetition interval ladder.
- exception: If no review items are due, then show an empty-queue notice on the review tab.
G:
- pre-condition: The student opens the Pomodoro focus timer.
- post-condition: The completed interval is logged and daily streak progress updates.
- exception: If the student cancels an active session early, then discard the partial interval on the timer screen.
H:
- pre-condition: The content reviewer is signed in and assigned to a subject queue.
- post-condition: The question status transitions to published or rejected with a reason.
- exception: If required rationale fields are empty, then block approval on the reviewer editor.
I:
- pre-condition: The administrator is signed in on the content generation console.
- post-condition: Validated draft questions are queued for content reviewer inspection.
- exception: If an item fails any of the eight sanity checks, then mark it rejected in the generation log.
J:
- pre-condition: The student is signed in and opens offline packs or privacy settings.
- post-condition: The offline bundle is cached locally or the requested data action completes.
- exception: If device storage is insufficient, then show a storage warning on the downloads screen.

## Basic flow
A:
1. The user opens the application. -> The sign-in page loads.
2. The user taps "Sign in with Google". -> The system redirects to Google OAuth Service.
3. The user approves access. -> {"Supabase creates the user session.", "The home dashboard loads."}
B:
1. The system administrator opens the user management panel. -> The account list loads.
2. The system administrator selects a user and changes their role. -> {"The role update is saved.", "An audit entry is recorded."}
C:
1. The student enters their scholarship track, major, exam date, and study window. -> The system validates the inputs.
2. The student completes the rapid diagnostic or self-assessment. -> {"Initial mastery levels are seeded.", "The four-phase calendar is generated."}
D:
1. The student opens a subtopic practice set. -> The system loads the first question and KaTeX formulas.
2. The student submits an answer choice. -> {"The system grades the response.", "Worked rationales for all four options appear."}
E:
1. The student starts a timed subtopic quiz or mock exam. -> The system starts the countdown timer without mid-exam hints.
2. The student finishes and submits the exam. -> {"The system scores all domains.", "The diagnostic error report loads."}
F:
1. The student opens the spaced-repetition queue. -> The system lists due review items.
2. The student answers each due item. -> {"The next interval is scheduled.", "Mastery status updates accordingly."}
G:
1. The student selects a Pomodoro preset and starts the timer. -> The countdown begins and runs in the background.
2. The focus interval completes. -> {"An audio alert plays.", "The focus log and mastery points increment."}
H:
1. The content reviewer opens a queued draft or flagged question. -> The item preview and rationales load.
2. The content reviewer edits if needed and selects approve or reject. -> The question status updates in the bank.
I:
1. The administrator selects a subtopic, difficulty, and batch size. -> The system sends a structured prompt to Gemini AI Service.
2. The service returns draft items. -> {"Automated sanity checks validate each item.", "Passing drafts enter the reviewer queue."}
J:
1. The student selects a subtopic bundle to download or requests a data export. -> The system packages the JSON payload.
2. The transfer completes. -> {"Offline packs are saved to local storage.", "Exported account data downloads as JSON."}
```
