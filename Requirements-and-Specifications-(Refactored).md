# Project: LingoFit Requirements & Specifications

---

## 1. Document Revision History

| Version | Date | Description |
| :---: | :---: | :--- |
| **V 1.0** | 2025-10-05 | Initial release of requirements specification. |
| **V 1.1** | 2025-10-18 | Iteration 2: User Interface requirements update. |
| **V 1.2** | 2025-11-02 | Iteration 3: User Interface requirements update. |
| **V 1.3** | 2025-11-16 | Iteration 4: UI/UX revisions following heuristic evaluation. |

---

## 2. Project Abstract

### 2.1 Context & Motivation
The landscape of **English education in South Korea** is shifting from a traditional focus on grammar and reading toward **practical communication skills**. This transition is driven by the Ministry of Education's **2025 revised curriculum**, which emphasizes communicative competence and increases the weight of speaking assessments. Consequently, there is a growing demand for effective listening and speaking practice tools.

### 2.2 The LingoFit Solution
LingoFit leverages the widespread adoption of mobile learning and AI personalization to address the gap in foundational listening skills. By providing **AI-generated audio content** tailored to the user's proficiency level and interests, LingoFit offers a **low-pressure, non-intrusive** learning experience. This approach allows users to practice daily during commutes or downtime, directly supporting the national goal of enhanced communicative competence.

---

## 3. Customer Segments

| Segment | Description | Needs & Goals |
| :--- | :--- | :--- |
| **Casual Learner** | Students or professionals with limited dedicated study time. | **Needs:** Flexible, bite-sized practice tools.<br>**Goal:** Maintain or improve basic listening skills during daily "downtime" (commutes, breaks). |
| **Dedicated Learner** | Individuals preparing for exams (TOEFL/IELTS) or career advancement. | **Needs:** High-relevance, industry-specific content.<br>**Goal:** Intensive, focused practice to achieve measurable proficiency gains. |

## 4. Competitive Landscape

The following analysis contrasts LingoFit's architecture against key competitors in the Korean market. While services like **Speak** utilize high-end AI, they focus on *Output (Speaking)*. LingoFit dominates the **Input (Listening)** niche by utilizing granular, implicit signals that standard apps ignore.

| Technical Feature | EBS Smart Listening | Duolingo | Speak | **LingoFit** |
| :--- | :---: | :---: | :---: | :---: |
| **Decoupled Proficiency**<br>*(Lexical vs. Syntactic)* | ❌<br><small>(Single Grade Level)</small> | ❌<br><small>(Linear Progression)</small> | $\Delta$<br><small>(Adaptive but unified)</small> | ✅<br><small>(Can mix C1 Vocab + A2 Grammar)</small> |
| **Implicit Adaptation**<br>*(Pause/Rewind Analysis)* | ❌<br><small>(Explicit Quiz Scores only)</small> | ❌<br><small>(Right/Wrong answers)</small> | ❌<br><small>(Speech accuracy)</small> | ✅<br><small>(Adapts to behavioral friction)</small> |
| **Context-Locked Dictionary**<br>*(LLM-generated Definition)* | $\Delta$<br><small>(Generic Lemma Lookup)</small> | $\Delta$<br><small>(Generic Translation)</small> | $\Delta$<br><small>(Context-aware translation)</small> | ✅<br><small>(Definitions generated for *specific* sentence)</small> |
| **Passive-First Design**<br>*(Hands-Free)* | ⚠️<br><small>(Requires focus)</small> | ❌<br><small>(Requires screen interaction)</small> | ❌<br><small>(Requires active speaking)</small> | ✅<br><small>(Full narrative audio)</small> |

### Core Differentiators (Technical Breakdown)

#### 1. Dual-Targeting Generation Pipeline
Most competitors use a single "Difficulty" metric (e.g., "Intermediate"). LingoFit's **Generation Pipeline** explicitly decouples **Lexical (Vocabulary)** and **Syntactic (Grammar)** levels.
* **The Advantage:** We can generate content with **"Advanced Vocabulary (C1)"** but **"Simple Sentence Structures (A2)"**. This allows users to acquire high-level industry terms without getting lost in complex grammar—a nuance impossible in standard linear curriculums.
* **Implementation:** The LLM prompt injects strict statistical tables (Average Sentence Length & Word Frequency %) to force adherence to specific CEFR targets.

#### 2. Implicit Behavioral Feedback Loop
Standard apps rely on explicit user input (e.g., "Was this hard?" or quiz scores). LingoFit captures **implicit friction signals** during the passive listening session.
* **The Advantage:** Users often overestimate their ability or skip feedback. By tracking **Pause Counts** (processing difficulty) and **Rewind Counts** (missed information) separately, our **6x3 Weight Matrix** adjusts the specific difficulty dimension (Speed vs. Syntax) that caused the struggle, without user intervention.

#### 3. Context-Locked Dictionary
Standard dictionaries look up the "base form" (lemma) of a word (e.g., clicking "running" shows "run").
* **The Advantage:** LingoFit saves the **Exact Form** and generates a definition specific to that **exact sentence context** (e.g., distinguishing "Bank" as a river edge vs. a financial institution). This prevents the "dictionary disconnect" often found in generic translation tools.

## 5. Functional Requirements (User Stories)

| ID | Role | Feature | User Story / Rationale | Acceptance Criteria |
| :--- | :--- | :--- | :--- | :--- |
| **FR-01** | Learner | **Personalized Audio** | **As a learner**, I want personalized AI audio tracks daily so that my practice stays relevant.<br>*(Rationale: Consistency depends on relevance.)* | 1. User sets level/interests.<br>2. Daily refresh generates new track.<br>3. Audio matches user profile. |
| **FR-02** | Growing User | **Level Adjustment** | **As a growing user**, I want to update my level/interests so the content evolves with me.<br>*(Rationale: Adapting to user growth.)* | 1. Navigate to 'Statistics'.<br>2. Retake placement test.<br>3. System updates profile immediately. |
| **FR-03** | User | **Interactive Transcript** | **As a user**, I want to tap words for definitions so I can learn without leaving the app.<br>*(Rationale: Unbroken immersion.)* | 1. Tap word in transcript.<br>2. Audio pauses.<br>3. Pop-up shows definition & example. |
| **FR-04** | Active Learner | **Vocabulary Saving** | **As a learner**, I want to save words with context so I can review them later.<br>*(Rationale: Context aids retention.)* | 1. Tap "Save" on word pop-up.<br>2. Word appears in Vocab tab.<br>3. Entry includes original sentence. |
| **FR-05** | Motivated User | **Progress Tracking** | **As a user**, I want to see my study streaks so I stay motivated.<br>*(Rationale: Visualizing effort.)* | 1. Dashboard shows total minutes.<br>2. Streak counter increments daily. |

# 6. User Interface Specifications

## 6.1 Overall UI Flow
The following diagram illustrates the complete user navigation path through the application, detailing the transitions between the Authentication, Onboarding, and Main Application layers.

<p align="center">
  <img src="INSERT_OVERALL_FLOW_IMAGE_LINK_HERE" alt="Overall UI Flow" width="600">
</p>
<br>

**Global Failure Handling:**
* **Authentication Failure:** If login or signup requests return a 401/400 error, the system displays a distinct error message (e.g., *"Login failed. Please check your username or password."*).
* **Generation Failure:** If the AI service fails to generate audio (503 error), a modal appears: *"Audio generation failed. Please try again."* with a retry action.
* **Network Interruptions:** If the internet connection drops during playback, the player pauses automatically and displays a toast notification: *"Connection lost. Attempting to reconnect…"*

---

## 6.2 Authentication Module

### 6.2.1 Login Page
The login interface serves as the primary entry point for registered users. It includes logic for persistent session management, enabling auto-login for users with valid tokens.

<p align="center">
  <img src="INSERT_LOGIN_IMAGE_LINK_HERE" alt="Login Screen" width="250">
</p>
<br>

* **Functionality:** Authenticates the user against the backend API. Upon success, stores the Access/Refresh tokens securely.
* **UI Components & Interactions:**
    * **Username Input:** Text field for user ID entry.
    * **Password Input:** Masked text field for secure password entry.
    * **Login Button:** Triggers the validation and API request.
* **Error Handling:**
    * *Invalid Credentials:* Displays "Incorrect username or password."
    * *Server Unreachable:* Displays "Unable to connect. Please try again later."
* **State Transition:**
    * On Success $\rightarrow$ **Home Screen**

### 6.2.2 Signup Page
The registration interface allows new users to create an account. It performs client-side validation before submitting data to the server.

<p align="center">
  <img src="INSERT_SIGNUP_IMAGE_LINK_HERE" alt="Signup Screen" width="250">
</p>
<br>

* **Functionality:** Registers a new user account with a unique username.
* **UI Components & Interactions:**
    * **Username Input:** Text field (alphanumeric validation).
    * **Password Input:** Masked text field (min 8 chars).
    * **Confirm Password:** Must match the Password Input.
    * **Sign Up Button:** Submits the registration form.
* **Error Handling:**
    * *Username Taken:* Displays "Username already taken."
    * *Password Mismatch:* Displays "Passwords do not match."
* **State Transition:**
    * On Success $\rightarrow$ **Login Page** $\rightarrow$ **Home Screen**

---

## 6.3 Onboarding Survey Module

### 6.3.1 Welcome & Level Assessment
This multi-step wizard initializes the user's profile. It captures the user's self-assessed CEFR level to seed the initial algorithm.

<p align="center">
  <img src="INSERT_SURVEY_1_LINK_HERE" alt="Survey Welcome" width="220">
  &nbsp;&nbsp;&nbsp;
  <img src="INSERT_SURVEY_2_LINK_HERE" alt="Level Selection" width="220">
</p>
<br>

* **Functionality:** Presents the application value proposition and captures the initial listening proficiency.
* **UI Components:**
    * **Radio Group (5 Levels):** Options ranging from "Beginner" to "Native Speaker".
    * **Navigation Buttons:** `Start` and `Next`.
* **Validation:**
    * Users cannot proceed without selecting a level option (Show toast: *"Please select a level"*).

### 6.3.2 Diagnostic Listening Test
An optional but recommended step where users listen to a sample audio track to verify their actual comprehension level.

<p align="center">
  <img src="INSERT_SURVEY_3_LINK_HERE" alt="Test Consent" width="220">
  &nbsp;&nbsp;&nbsp;
  <img src="INSERT_SURVEY_4_LINK_HERE" alt="Listening Test" width="220">
</p>
<br>

* **Functionality:** Plays a standard audio clip corresponding to the selected level. The user rates their understanding using a slider.
* **UI Components:**
    * **Audio Player Controls:** Play/Pause.
    * **Comprehension Slider:** Continuous slider (0-100%).
    * **Action Buttons:** `Take Test` or `Skip`.
* **Error Handling:**
    * *Audio Load Fail:* Displays "Audio failed to load. Please check network."
* **State Transition:**
    * Steps n through n+1 (Test progression).

### 6.3.3 Topic Preference
The final step of onboarding where users select themes to personalize their daily content generation.

<p align="center">
  <img src="INSERT_SURVEY_9_LINK_HERE" alt="Topic Selection" width="250">
</p>
<br>

* **Functionality:** Updates the user's interest vector in the database.
* **UI Components:**
    * **Multi-Select Chips:** Grid of topics (e.g., Travel, Business, Daily Life).
    * **Complete Button:** Finalizes onboarding.
* **State Transition:**
    * On Complete $\rightarrow$ **Home Screen**

---

## 6.4 Main Application Features

### 6.4.1 Home Screen (Dashboard)
The central hub providing access to the core features and navigation tabs.

<p align="center">
  <img src="INSERT_HOME_IMAGE_LINK_HERE" alt="Home Screen" width="250">
</p>
<br>

* **Functionality:** Displays the user's current status and provides the primary call-to-action for learning.
* **UI Components:**
    * **"Create My Audio" Button:** Triggers the AI generation pipeline.
    * **Bottom Navigation Bar:** Tabs for `Vocabulary`, `Statistics`, and `Profile`.
* **Error Handling:**
    * *Generation Error:* Displays a retry modal if the AI service is unavailable.
* **State Transition:**
    * "Create Audio" $\rightarrow$ **Listening Session**

### 6.4.2 Listening Session (Player)
The core learning interface featuring synchronized audio and text.

<p align="center">
  <img src="INSERT_LISTENING_IMAGE_LINK_HERE" alt="Listening Screen" width="250">
</p>
<br>

* **Functionality:** Streams the AI-generated MP3 while displaying the interactive transcript. The currently spoken sentence is visually highlighted to aid tracking.
* **UI Components:**
    * **Interactive Text:** Tappable words for dictionary lookup.
    * **Player Controls:** Play, Pause, Seek bar.
    * **Add Button (+):** Quick-save current word to vocabulary.
* **State Transition:**
    * On Completion $\rightarrow$ **Feedback Screen**

### 6.4.3 Contextual Dictionary (Pop-up)
A modal interface that appears when a user interacts with the transcript.

<p align="center">
  <img src="INSERT_POPUP_IMAGE_LINK_HERE" alt="Dictionary Popup" width="250">
</p>
<br>

* **Functionality:** Pauses audio playback and fetches the definition of the tapped word. It provides the translation relevant to the *specific context* of the sentence.
* **UI Components:**
    * **Definition Card:** Shows word, part of speech, and meaning.
    * **"Save Word" Button:** Commits the word and context sentence to the database.
* **Error Handling:**
    * *Lookup Fail:* Displays "Word details unavailable."

### 6.4.4 Session Feedback
A mandatory post-session screen to collect user sentiment for the Reinforcement Learning model.

<p align="center">
  <img src="INSERT_FEEDBACK_IMAGE_LINK_HERE" alt="Feedback Screen" width="250">
</p>
<br>

* **Functionality:** Collects explicit signals on difficulty and comprehension to update the user's proficiency level.
* **UI Components:**
    * **Likert Scale:** 5-point rating for difficulty.
    * **Submit Button:** Posts feedback to the API.
* **State Transition:**
    * On Submit $\rightarrow$ **Home Screen**

---

## 6.5 Data & Settings Modules

### 6.5.1 Vocabulary Screen
A repository of all saved learning materials.

<p align="center">
  <img src="INSERT_VOCAB_IMAGE_LINK_HERE" alt="Vocabulary Screen" width="250">
</p>
<br>

* **Functionality:** Lists saved words with their definitions and the original example sentences from the audio.
* **UI Components:**
    * **Search Bar:** Filters the list by keyword.
    * **Sort Controls:** Toggles between A-Z, Newest, and Oldest.
    * **List Items:** Expandable cards showing detailed word info.

### 6.5.2 Statistics Screen
The user's progress report and achievement tracker.

<p align="center">
  <img src="INSERT_STATS_IMAGE_LINK_HERE" alt="Stats Screen" width="250">
  &nbsp;&nbsp;&nbsp;
  <img src="INSERT_BADGE_IMAGE_LINK_HERE" alt="Badge Detail" width="250">
</p>
<br>

* **Functionality:** Visualizes learning metrics (Total Minutes, Streak) and gamification elements (Badges).
* **UI Components:**
    * **Status Cards:** Read-only displays for numerical data.
    * **Badge Grid:** Tappable icons that open a detail modal explaining the achievement criteria.

### 6.5.3 Profile & Settings
Account management and security settings.

<p align="center">
  <img src="INSERT_PROFILE_IMAGE_LINK_HERE" alt="Profile Screen" width="220">
  &nbsp;&nbsp;
  <img src="INSERT_CHANGE_PW_LINK_HERE" alt="Change Password" width="220">
  &nbsp;&nbsp;
  <img src="INSERT_DELETE_LINK_HERE" alt="Delete Account" width="220">
</p>
<br>

* **Functionality:** Provides access to authentication management and data deletion.
* **UI Components:**
    * **Change Password:** Form with validation for current vs. new password.
    * **Logout:** Triggers a confirmation modal before clearing local tokens.
    * **Delete Account:** Triggers a high-friction confirmation modal before permanently removing user data.
* **Error Handling:**
    * *Deletion Fail:* Displays "Failed to delete account. Please try again."