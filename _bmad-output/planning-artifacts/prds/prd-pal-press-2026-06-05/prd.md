---
title: "PRD: Pal Press"
status: final
created: 2026-06-05
updated: 2026-06-06
---

# PRD: Pal Press

## 0. Document Purpose

This PRD captures the first useful version of Pal Press: a hobby-grade web app for recording heart palpitation occurrences with as little friction as possible, then reviewing the saved history later. It is written for downstream UX, architecture, and implementation work. Requirements use stable `FR` IDs and assumptions are tagged inline for later confirmation.

## 1. Vision

Pal Press is a simple private symptom diary for moments when palpitations happen and memory is unreliable. The main experience should be almost primitive in the best way: open the app, press and hold one button for the duration of the palpitation, release when it ends, and trust that the start time and duration were saved.

The app is not a medical monitor, diagnostic tool, emergency triage system, or replacement for clinician advice. Its purpose is to make a useful record easier to create and easier to review, especially when discussing recurring symptoms with a GP or cardiologist.

For v1, usefulness beats completeness. If the app makes recording feel fiddly, it has failed.

## 2. Target User

### 2.1 Jobs To Be Done

- When I feel palpitations, I want to record exactly when they happened and roughly how long they lasted without typing or making decisions in the moment.
- When I review my history, I want a clear list of occurrences so I can spot frequency and duration patterns.
- When I remember context later, I want to add notes to a specific occurrence.
- When symptoms feel worrying, I need the app to avoid false reassurance and point me toward appropriate medical help boundaries.

### 2.2 Key User Journeys

- **UJ-1. Gareth's wife records an occurrence while it is happening.**
  - **Persona + context:** Gareth's wife notices palpitations and wants to capture the episode without stopping to type.
  - **Entry state:** She opens the web app on her phone or nearby device. `[ASSUMPTION: mobile web is the primary use surface, even though the app is a web app.]`
  - **Path:** She sees one prominent button, touches and holds it while the palpitations continue, then releases when they stop.
  - **Climax:** The app saves an occurrence with a start timestamp and duration, then shows that it was recorded.
  - **Resolution:** She can optionally add a Note immediately, skip it, or open the Occurrence later from History to add context.
  - **Edge case:** If she records by mistake, she can delete the mistaken Occurrence. Editing start time or duration is deferred beyond MVP.

- **UJ-2. Gareth's wife reviews the occurrence history later.**
  - **Persona + context:** Later, when calm, she wants to see what has been happening over time.
  - **Entry state:** She opens the history view.
  - **Path:** She sees saved occurrences ordered by most recent first, including start date/time and duration. She opens an occurrence and adds or edits a note.
  - **Climax:** The list gives her a trustworthy record she did not have to reconstruct from memory.
  - **Resolution:** She can use the history for her own awareness or as context in a medical conversation.

## 3. Glossary

- **Occurrence** - One saved palpitation episode, with a start timestamp, end timestamp or duration, and optional note.
- **Recording Button** - The primary press-and-hold control used to start and stop recording an Occurrence.
- **History** - The server-side list of saved Occurrences shown to the user.
- **Note** - Optional free-text context attached to an Occurrence.
- **Red-Flag Guidance** - Static safety copy that tells the user when to seek medical help; it must not diagnose or reassure.

## 4. Features

### 4.1 Press-and-Hold Occurrence Recording

**Description:** The user records an Occurrence by holding the Recording Button for the duration of the palpitations. The system records the start timestamp when the press begins and the duration when the press ends. Realizes UJ-1.

**Functional Requirements:**

#### FR-1: Start Recording On Press

The user can start recording an Occurrence by pressing and holding the Recording Button.

**Consequences (testable):**
- The app records a start timestamp at the start of the hold.
- The app visually indicates that recording is active while the button remains held.
- The app does not require typing, menu selection, or confirmation before recording starts.

#### FR-2: Stop Recording On Release

The user can stop recording an Occurrence by releasing the Recording Button.

**Consequences (testable):**
- The app records the end timestamp or computes a duration when the hold ends.
- The saved Occurrence includes start date/time and duration.
- The user receives immediate confirmation that the Occurrence was saved.

#### FR-3: Prevent Empty Or Accidental Records

The system must handle very short presses gracefully. `[ASSUMPTION: presses under 1 second should ask for confirmation or be discarded to prevent accidental records.]`

**Consequences (testable):**
- A tap that is shorter than the configured minimum duration does not silently create a misleading Occurrence.
- The user can understand whether a short press was saved, discarded, or needs confirmation.

### 4.2 Server-Side Occurrence History

**Description:** The app stores Occurrences server-side and provides a simple History view for later review. Realizes UJ-2.

**Functional Requirements:**

#### FR-4: Persist Occurrences Server-Side

The system saves each Occurrence in server-side storage.

**Consequences (testable):**
- Reloading the browser does not lose saved Occurrences.
- The History view retrieves records from server-side storage rather than only local browser state.
- Each Occurrence has a stable identifier.

#### FR-5: Display Occurrence History

The user can view a list of saved Occurrences.

**Consequences (testable):**
- The list shows Occurrences in reverse chronological order by start time.
- Each list item shows start date, start time, and duration.
- The list is readable on a mobile viewport.

#### FR-6: Add And Edit Occurrence Notes

The user can add or edit a Note for an Occurrence immediately after recording or later from History.

**Consequences (testable):**
- After an Occurrence is saved, the app offers a Note field or clear action to add a Note.
- The user can skip immediate Note entry without losing the Occurrence.
- The user can open an Occurrence from History and add or edit a Note.
- Existing Notes are visible when reviewing History.
- Editing a Note does not change the Occurrence start timestamp or duration.

#### FR-7: Delete Mistaken Occurrences

The user can delete an Occurrence that was recorded by mistake.

**Consequences (testable):**
- The user can delete an Occurrence from History.
- The app asks for confirmation before deleting an Occurrence.
- Deleting an Occurrence removes it from History for that authenticated user.
- The user cannot edit Occurrence start time or duration in MVP.

### 4.3 Authentication And Private Access

**Description:** The app protects server-side History behind proper third-party authentication so private health-adjacent records are not exposed to anyone who can access the URL. `[ASSUMPTION: Google account login is acceptable for v1, either directly through Google OAuth or through a third-party auth service that supports Google login.]`

**Functional Requirements:**

#### FR-8: Require Authentication For App Access

The user must authenticate before viewing or creating Occurrences.

**Consequences (testable):**
- An unauthenticated visitor cannot view History.
- An unauthenticated visitor cannot create, edit, or delete Occurrences.
- After successful authentication, the user can access the Recording Button and History.

#### FR-9: Support Third-Party Login

The app must support login through a third-party identity provider.

**Consequences (testable):**
- The user can sign in using a Google account or equivalent third-party login configured for v1.
- The app does not store raw passwords.
- The authenticated user's Occurrences are associated with that user's account.

### 4.4 UK/NHS-Oriented Safety And Boundaries

**Description:** The app presents lightweight UK/NHS-oriented Red-Flag Guidance without turning the product into a triage flow. The copy should be calm, visible, source-aligned, and clearly non-diagnostic.

**Functional Requirements:**

#### FR-10: Show Non-Diagnostic Product Boundary

The app must state that it records user-entered symptom occurrences and does not diagnose, monitor, or detect heart conditions.

**Consequences (testable):**
- The boundary is visible during first use or in an accessible info area. `[ASSUMPTION: v1 can use a short static info panel rather than an onboarding flow.]`
- The app does not use language such as "normal", "safe", "detected", or "all clear" for palpitations.

#### FR-11: Show Red-Flag Guidance

The app must include static UK/NHS-oriented Red-Flag Guidance for symptoms that warrant urgent care.

**Consequences (testable):**
- The guidance mentions seeking urgent help for palpitations that do not go away, or palpitations with chest pain, shortness of breath, feeling faint, or fainting.
- The guidance refers users to NHS-style routes such as 999 for emergencies and NHS 111/GP surgery for urgent non-emergency advice, without making personalized recommendations.
- The guidance uses source-aligned wording and avoids diagnosis, reassurance, or personalized medical advice.
- The guidance is available without interrupting the press-and-hold recording flow.

## 5. Non-Goals

- Detecting palpitations automatically.
- Diagnosing arrhythmia, AFib, heart attack, anxiety, or any other condition.
- Replacing emergency care, GP advice, or clinician monitoring.
- Integrating with Apple Health, wearable ECGs, smart watches, or external heart monitors in v1.
- Analytics, trend interpretation, clinical reports, or automated recommendations in v1.
- Multi-user account management beyond what is necessary for private access. `[ASSUMPTION: this is a single-household/single-user tool in v1.]`

## 6. MVP Scope

### 6.1 In Scope

- One press-and-hold Recording Button.
- Timestamp and duration capture.
- Server-side persistence.
- History list with start date/time and duration.
- Add/edit Note per Occurrence.
- Delete mistaken Occurrences.
- Static safety and non-diagnostic copy.
- UK/NHS-oriented Red-Flag Guidance.
- Mobile-friendly web UI.

### 6.2 Out of Scope for MVP

- Automatic symptom detection.
- Wearable integrations.
- Export to PDF/CSV. Deferred unless appointment-sharing becomes a clear need.
- Charts or frequency summaries.
- Editing Occurrence start time or duration. Deferred to a future version if correction becomes important.
- Push notifications or reminders.
- Formal medical-device compliance work.

## 7. Privacy, Data, And Accessibility Requirements

These requirements are intentionally lightweight for a hobby app, but they are load-bearing because the History contains health-adjacent personal data.

- **NFR-1: Private by default.** Occurrences and Notes are only visible to the authenticated account that created them.
- **NFR-2: Minimal data.** The app stores only the data needed for the product: authenticated user identifier, Occurrence timestamps/duration, Note text, and basic created/updated metadata.
- **NFR-3: Secure transport.** The deployed app uses HTTPS for authentication and app traffic.
- **NFR-4: No password storage.** Authentication is delegated to a third-party provider; the app does not collect or store raw passwords.
- **NFR-5: Mobile accessibility.** The Recording Button must be large enough for comfortable touch use, visually clear while recording, and operable without relying on colour alone.
- **NFR-6: No medical inference.** The system stores and displays user-recorded Occurrences only; it does not classify, score, diagnose, or reassure based on the data.

## 8. Success Metrics

For this hobby-grade MVP, success is qualitative: Gareth's wife can reliably record episodes in the moment without friction and can later review a trustworthy list without needing Gareth to reconstruct or repair the data.

**Counter-metric:** Do not optimize for more engagement. The healthiest version of the app may be used rarely and briefly.

## 9. Non-Blocking Follow-Ups

1. **Authentication provider choice.** Owner: architecture/implementation. Revisit when choosing the stack. Google login is the product requirement; the specific auth service remains open.
2. **Exact Red-Flag Guidance wording.** Owner: UX/implementation. Revisit when writing UI copy. Wording should be UK/NHS-oriented and validated against the live NHS heart palpitations guidance before release.

## 10. Assumptions Index

- UJ-1 - Mobile web is the primary use surface, even though the app is a web app.
- FR-3 - Presses under 1 second should ask for confirmation or be discarded to prevent accidental records.
- Authentication And Private Access - Google account login is acceptable for v1, either directly through Google OAuth or through a third-party auth service that supports Google login.
- FR-10 - v1 can use a short static info panel rather than an onboarding flow.
- Non-Goals - This is a single-household/single-user tool in v1.

## 11. Source References

- NHS, "Heart palpitations": https://www.nhs.uk/symptoms/heart-palpitations/. Checked 2026-06-06 for UK/NHS-oriented red-flag guidance.
