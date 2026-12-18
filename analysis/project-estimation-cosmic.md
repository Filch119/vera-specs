# Project Estimation (COSMIC)

TITLE: Development of a Web and Android-based Mastery-Based Study and Practice App using React, Capacitor, and Supabase for DOST Scholarship and JLSS Examinees
TEAM: Verifai

## Estimate

```
# Project Estimation (Target)
Vera

## Data List
Data Group
User Accounts
Google OAuth Profile
Study Plans
Questions
Question Reports
Practice Attempts and Mastery
Quizzes and Mock Exams
Focus Logs and Streaks
Offline Practice Packs
AI Generation Batches
Gemini AI Drafts
Curriculum Metadata

## Process List
Process,Functional Process,Layer,Trigger,User
Authenticate user,Sign in with Google,Back-end,User taps Sign in with Google,Student
Authenticate user,Sign out of session,Back-end,User taps Sign out,Student
Authenticate user: Browse public preview,View curriculum map and notes,Front-end (Web),Guest opens curriculum preview,Guest
Authenticate user: Browse public preview,Submit preview question set,Front-end (Web),Guest submits five-item preview,Guest
Authenticate user: Show authentication error,Display sign-in failure notice,Front-end (Web),OAuth callback returns error,Student
Manage user accounts,Update user role and status,Back-end,System administrator submits role change,System Administrator
Configure study plan,Save onboarding and phase calendar,Back-end,Student submits track and exam date,Student
Configure study plan: Run diagnostic assessment,Submit rapid diagnostic baseline,Back-end,Student completes diagnostic or self-rating,Student
Configure study plan: Recover missed study days,Recalculate schedule on missed days,Back-end,Student opens calendar after missed days,Student
Practice topic questions,Submit topic practice answer,Back-end,Student selects answer choice,Student
Practice topic questions: View progressive hints,Reveal progressive hint,Front-end (Web),Student taps Show hint,Student
Practice topic questions: Flag inaccurate question,Submit question error report,Back-end,Student submits flagged issue tag,Student
Take quizzes and mock exams,Start and submit timed assessment,Back-end,Student starts or submits quiz or mock,Student
Take quizzes and mock exams: View diagnostic report,Generate mock exam diagnostic report,Back-end,Timed assessment completes,Student
Review spaced-repetition queue,Submit spaced-repetition review,Back-end,Student answers due review item,Student
Track focus and streaks,Log completed Pomodoro interval,Front-end (Android),Focus timer interval finishes,Student
Review question drafts,Approve or reject question draft,Back-end,Content reviewer submits review decision,Content Reviewer
Generate AI question batches,Create AI generation batch,Back-end,Administrator submits batch request,Administrator
Generate AI question batches: Validate generated drafts,Run automated sanity checks on drafts,Back-end,Gemini AI Service returns draft payload,Administrator
Manage offline packs and data,Download and sync offline pack,Front-end (Android),Student downloads pack or reconnects,Student
Manage offline packs and data: Export account data,Export personal data as JSON,Back-end,Student requests JSON data export,Student
Manage offline packs and data: Delete account,Delete student account and logs,Back-end,Student confirms account deletion,Student

## Movement List
Process,Functional Process,Movement,Data Group
Authenticate user,Sign in with Google,Entry,Google OAuth Profile
Authenticate user,Sign in with Google,Read,User Accounts
Authenticate user,Sign in with Google,Write,User Accounts
Authenticate user,Sign in with Google,Exit,User Accounts
Authenticate user,Sign out of session,Entry,User Accounts
Authenticate user,Sign out of session,Write,User Accounts
Authenticate user,Sign out of session,Exit,User Accounts
Authenticate user: Browse public preview,View curriculum map and notes,Entry,Curriculum Metadata
Authenticate user: Browse public preview,View curriculum map and notes,Read,Curriculum Metadata
Authenticate user: Browse public preview,View curriculum map and notes,Exit,Curriculum Metadata
Authenticate user: Browse public preview,Submit preview question set,Entry,Questions
Authenticate user: Browse public preview,Submit preview question set,Read,Questions
Authenticate user: Browse public preview,Submit preview question set,Exit,Questions
Authenticate user: Show authentication error,Display sign-in failure notice,Entry,Google OAuth Profile
Authenticate user: Show authentication error,Display sign-in failure notice,Exit,Google OAuth Profile
Manage user accounts,Update user role and status,Entry,User Accounts
Manage user accounts,Update user role and status,Read,User Accounts
Manage user accounts,Update user role and status,Write,User Accounts
Manage user accounts,Update user role and status,Exit,User Accounts
Configure study plan,Save onboarding and phase calendar,Entry,Study Plans
Configure study plan,Save onboarding and phase calendar,Read,Curriculum Metadata
Configure study plan,Save onboarding and phase calendar,Write,Study Plans
Configure study plan,Save onboarding and phase calendar,Exit,Study Plans
Configure study plan: Run diagnostic assessment,Submit rapid diagnostic baseline,Entry,Practice Attempts and Mastery
Configure study plan: Run diagnostic assessment,Submit rapid diagnostic baseline,Read,Questions
Configure study plan: Run diagnostic assessment,Submit rapid diagnostic baseline,Write,Practice Attempts and Mastery
Configure study plan: Run diagnostic assessment,Submit rapid diagnostic baseline,Exit,Practice Attempts and Mastery
Configure study plan: Recover missed study days,Recalculate schedule on missed days,Entry,Study Plans
Configure study plan: Recover missed study days,Recalculate schedule on missed days,Read,Study Plans
Configure study plan: Recover missed study days,Recalculate schedule on missed days,Write,Study Plans
Configure study plan: Recover missed study days,Recalculate schedule on missed days,Exit,Study Plans
Practice topic questions,Submit topic practice answer,Entry,Practice Attempts and Mastery
Practice topic questions,Submit topic practice answer,Read,Questions
Practice topic questions,Submit topic practice answer,Write,Practice Attempts and Mastery
Practice topic questions,Submit topic practice answer,Exit,Questions
Practice topic questions: View progressive hints,Reveal progressive hint,Entry,Questions
Practice topic questions: View progressive hints,Reveal progressive hint,Read,Questions
Practice topic questions: View progressive hints,Reveal progressive hint,Exit,Questions
Practice topic questions: Flag inaccurate question,Submit question error report,Entry,Question Reports
Practice topic questions: Flag inaccurate question,Submit question error report,Read,Question Reports
Practice topic questions: Flag inaccurate question,Submit question error report,Write,Question Reports
Practice topic questions: Flag inaccurate question,Submit question error report,Write,Questions
Practice topic questions: Flag inaccurate question,Submit question error report,Exit,Question Reports
Take quizzes and mock exams,Start and submit timed assessment,Entry,Quizzes and Mock Exams
Take quizzes and mock exams,Start and submit timed assessment,Read,Questions
Take quizzes and mock exams,Start and submit timed assessment,Write,Quizzes and Mock Exams
Take quizzes and mock exams,Start and submit timed assessment,Exit,Quizzes and Mock Exams
Take quizzes and mock exams: View diagnostic report,Generate mock exam diagnostic report,Entry,Quizzes and Mock Exams
Take quizzes and mock exams: View diagnostic report,Generate mock exam diagnostic report,Read,Quizzes and Mock Exams
Take quizzes and mock exams: View diagnostic report,Generate mock exam diagnostic report,Write,Practice Attempts and Mastery
Take quizzes and mock exams: View diagnostic report,Generate mock exam diagnostic report,Exit,Quizzes and Mock Exams
Review spaced-repetition queue,Submit spaced-repetition review,Entry,Practice Attempts and Mastery
Review spaced-repetition queue,Submit spaced-repetition review,Read,Questions
Review spaced-repetition queue,Submit spaced-repetition review,Write,Practice Attempts and Mastery
Review spaced-repetition queue,Submit spaced-repetition review,Exit,Practice Attempts and Mastery
Track focus and streaks,Log completed Pomodoro interval,Entry,Focus Logs and Streaks
Track focus and streaks,Log completed Pomodoro interval,Read,Focus Logs and Streaks
Track focus and streaks,Log completed Pomodoro interval,Write,Focus Logs and Streaks
Track focus and streaks,Log completed Pomodoro interval,Exit,Focus Logs and Streaks
Review question drafts,Approve or reject question draft,Entry,Questions
Review question drafts,Approve or reject question draft,Read,Questions
Review question drafts,Approve or reject question draft,Write,Questions
Review question drafts,Approve or reject question draft,Write,Question Reports
Review question drafts,Approve or reject question draft,Exit,Questions
Generate AI question batches,Create AI generation batch,Entry,AI Generation Batches
Generate AI question batches,Create AI generation batch,Read,Curriculum Metadata
Generate AI question batches,Create AI generation batch,Write,AI Generation Batches
Generate AI question batches,Create AI generation batch,Exit,AI Generation Batches
Generate AI question batches: Validate generated drafts,Run automated sanity checks on drafts,Entry,Gemini AI Drafts
Generate AI question batches: Validate generated drafts,Run automated sanity checks on drafts,Read,Questions
Generate AI question batches: Validate generated drafts,Run automated sanity checks on drafts,Write,Questions
Generate AI question batches: Validate generated drafts,Run automated sanity checks on drafts,Write,AI Generation Batches
Generate AI question batches: Validate generated drafts,Run automated sanity checks on drafts,Exit,AI Generation Batches
Manage offline packs and data,Download and sync offline pack,Entry,Offline Practice Packs
Manage offline packs and data,Download and sync offline pack,Read,Questions
Manage offline packs and data,Download and sync offline pack,Write,Offline Practice Packs
Manage offline packs and data,Download and sync offline pack,Write,Practice Attempts and Mastery
Manage offline packs and data,Download and sync offline pack,Exit,Offline Practice Packs
Manage offline packs and data: Export account data,Export personal data as JSON,Entry,User Accounts
Manage offline packs and data: Export account data,Export personal data as JSON,Read,User Accounts
Manage offline packs and data: Export account data,Export personal data as JSON,Read,Study Plans
Manage offline packs and data: Export account data,Export personal data as JSON,Read,Practice Attempts and Mastery
Manage offline packs and data: Export account data,Export personal data as JSON,Read,Quizzes and Mock Exams
Manage offline packs and data: Export account data,Export personal data as JSON,Read,Focus Logs and Streaks
Manage offline packs and data: Export account data,Export personal data as JSON,Exit,User Accounts
Manage offline packs and data: Delete account,Delete student account and logs,Entry,User Accounts
Manage offline packs and data: Delete account,Delete student account and logs,Write,User Accounts
Manage offline packs and data: Delete account,Delete student account and logs,Write,Study Plans
Manage offline packs and data: Delete account,Delete student account and logs,Write,Practice Attempts and Mastery
Manage offline packs and data: Delete account,Delete student account and logs,Write,Focus Logs and Streaks
Manage offline packs and data: Delete account,Delete student account and logs,Exit,User Accounts
```
