# LingoFit Project Documentation
AI시대에서 살아남고 싶은 컴공생 모임 (Team 4)

---

# 1. Document Revision History

| Version | Date | Description |
| :--- | :--- | :--- |
| **V 1.0** | 2025-10-05 | Initial version |

---

# 2. Project Abstract

The landscape of **English education in South Korea** is shifting significantly, moving away from a traditional focus on grammar and reading comprehension toward **practical English communication skills**. This change is driven by the Ministry of Education's **2025 revised curriculum**, which formalizes the goal to strengthen communicative competence by increasing the weighting of **English speaking assessments** in schools.

This national pivot is also evident in elite educational trends, such as the rise of one-on-one native speaker tutoring and English debate programs.

### The LingoFit Solution

Capitalizing on two key facts—that **over 60% of students utilize online platforms** and that **AI-based personalized learning is rapidly expanding**—our application, **LingoFit**, directly addresses the need for foundational listening skills.

LingoFit provides:
* **AI-generated, personalized** English listening audios.
* Content **tailored** to the user's proficiency level and specific interests.
* A **low-pressure** method of practice.

By offering content that users can listen to daily and lightly (e.g., during commutes or short breaks), LingoFit uniquely focuses on improving **listening comprehension** in a non-intrusive way, directly supporting the national goal of achieving stronger overall communicative competence.

---

# 3. Customer Segments

### General Audience

The general audience is the South Korean population seeking to improve English listening skills through flexible, low-pressure methods.

### Specific Types

#### 1. Casual Learner
Casual Learners are individuals who need foundational listening practice but lack dedicated time for intensive study due to academic demands. They seek a low-pressure, flexible tool to use during commutes, short breaks, or other daily "downtime" to strengthen basic comprehension.

#### 2. Dedicated Learner
Dedicated Learners are individuals committed to specific career advancement or preparing for international exams (TOEFL/IELTS). They require a highly relevant and effective tool for practicing industry-specific or high-level English listening after work, seeking high value from a low-commitment, focused practice session.


---
# 4. Competitive Landscape
# Competitive Analysis: LingoFit vs. Market

This table compares LingoFit against key competitors based on core functional requirements.

| Feature | Duolingo Max | Babbel | Langua | Talkpal | LingoFit |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Listening-Focused Content** | $\Delta$ | X | X | X | O |
| **AI Personalization (level)** | O | $\Delta$ (course / Scenario based) | O | O | O |
| **AI Personalization (interest)** | $\Delta$ (in lesson) | $\Delta$ (course topics) | O | O | O |
| **Low-pressure (passive learning)** | $\Delta$ (short lessons) | X | X (requires active chat) | X (requires active chat) | O |
| **AI-generated daily audio** | X | X | X | X | O |

---
### Key
* **O (Circle):** Fully supports the feature.
* **$\Delta$ (Triangle):** Supports the feature partially or with significant limitations.
* **X (Cross):** Does not support the feature.

---

# 5. Functional Requirements (User Stories)

These requirements outline the specific functions LingoFit must perform to meet user needs.

## Personalized Audio Generation

| Role | Goal | Rationale |
| :--- | :--- | :--- |
| **As a learner** | I want to receive a new, **personalized AI-generated audio track daily** | so that my practice is consistently relevant to my level and interests. |

**Acceptance Criteria:**
* **Given** the user has set their level and interests,
* **When** the user creates the audio (or logs in after the daily refresh),
* **Then** a new audio track, suitable for their proficiency level and incorporating their chosen interests, should be available.

## Level and Interest Customization

| Role | Goal | Rationale |
| :--- | :--- | :--- |
| **As a growing user** | I want to **easily change my saved level and interest settings** | so that the AI content adjusts to match my current skill growth and preferences. |

**Acceptance Criteria:**
* **Given** the user wants to have their levels rechecked,
* **When** the user navigates to the “statistics” tab,
* **Then** the user should be able to take the placement test they took at the beginning again to have their levels rechecked.

## Interactive Transcript and Vocabulary Access

| Role | Goal | Rationale |
| :--- | :--- | :--- |
| **As a comprehension-focused user** | I want to **tap any word in the transcript for an instant definition** | so that I can quickly clarify vocabulary without breaking immersion. |

**Acceptance Criteria:**
* **Given** the interactive transcript is displayed,
* **When** the user taps an unfamiliar word,
* **Then** the audio should pause, and a pop-up should display the word's definition and a simple example sentence.

## Vocabulary Saving and Review

| Role | Goal | Rationale |
| :--- | :--- | :--- |
| **As an active learner** | I want to save words from the transcript to a vocabulary list that includes the definition and the original sentence context | so that I can easily review and reinforce new words for better retention. |

**Acceptance Criteria:**
* **Given** the user is viewing the transcript and has tapped an unfamiliar word,
* **When** the user selects the **"Save to Vocabulary"** option from the definition pop-up and then navigates to the Vocabulary Tab,
* **Then** the word should be displayed in the list along with its definition and the exact sentence from the transcript where it appeared.

## Progress Tracking

| Role | Goal | Rationale |
| :--- | :--- | :--- |
| **As a motivated user** | I want to view a dashboard showing my **total listening minutes and practice streak** | so that I can track my consistency and overall effort. |

**Acceptance Criteria:**
* **Given** the user completes audio tracks,
* **When** the user views the progress dashboard,
* **Then** their accumulated listening time should be displayed and their consecutive practice streak should be accurate.

---

# 6. Non-Functional Requirements (Performance & Quality)

These requirements define the criteria used to judge the operation of the system, rather than specific behaviors.

| Requirement | Metric / Constraint | Rationale |
| :--- | :--- | :--- |
| **AI Audio Generation Latency** | The time from the user's initial setup/request to the delivery of the daily personalized audio track must not exceed **5 seconds**. | Ensures a feeling of instant, reliable content availability for the user's daily session. |
| **Playback Responsiveness** | The time required to start or pause the audio playback (from user tap) must be instantaneous, with a maximum latency of **100 milliseconds**. | Supports passive, interruption-free listening, especially important during commutes or short breaks. |
| **Vocabulary Pop-up Latency** | The definition pop-up (upon tapping a word in the transcript) must appear within **300 milliseconds**. | Ensures vocabulary clarification is fast and minimally intrusive to the learning flow. |
| **AI Content Quality** | The AI-generated audio must be **fully grammatically correct** and use **natural, human-like voice synthesis**. | Prevents confusion, poor habit formation, and learner frustration, ensuring high-quality input. |

# 7. User Interface Requirements

## 7.1 Overall UI Flow

**UI Transition Sequence:**
<img width="90%" alt="image" src="https://github.com/user-attachments/assets/38b9e682-3dd2-4009-bb41-79795991d799" />


**Failure Handling Overview:**
- If login/signup fails (e.g., invalid credentials, network issue):  
  → Error message shown: *“Login failed. Please check your username or password.”*  
- If AI audio generation fails:  
  → Pop-up shown: *“Audio generation failed. Please try again.”* with retry button.  
- If the internet connection drops during playback:  
  → Playback pauses automatically with message *“Connection lost. Attempting to reconnect…”*  

---

## 7.2 Login / Signup Page

### 7.2.1 Login Page
- **Functionality:**  
  Users log in with their username and password. Automatic login occurs after the first successful attempt.
- **User Inputs:**  
  - Text fields: `username`, `password`  
  - Button: `Login`
- **Failure Case:**  
  - If credentials are incorrect, show: *“Incorrect username or password.”*  
  - If server unreachable, show: *“Unable to connect. Please try again later.”*
- **Transitions:**  
  `Login Page → Home Screen` (on success)

<img width="250" alt="Login Page" src="https://github.com/user-attachments/assets/eb881d7a-9b16-49b1-b69d-5dca12affaf7" />

---

### 7.2.2 Signup Page
- **Functionality:**  
  New users create an account with a unique username and password.
- **User Inputs:**  
  - Text fields: `username`, `password`, `confirm password`
  - Button: `Sign Up`
- **Failure Case:**  
  - If username already exists, show: *“Username already taken.”*  
  - If password confirmation fails, show: *“Passwords do not match.”*
- **Transitions:**  
  `Signup Page → Login Page → Home Screen`

> _Feature not yet implemented._

---

## 7.3 Home Screen
- **Functionality:**  
  Main dashboard where users start daily AI listening sessions.  
  Users can select preferred themes (based on onboarding survey) or use the “랜덤 생성하기” button for random theme/mood sessions.
- **User Inputs:**  
  - Theme selector (dropdown or buttons)  
  - “랜덤 생성하기” button  
  - “시작하기” button to begin session
- **Transitions:**  
  `Home Screen → Listening Screen` (when “시작하기” pressed)  
  `Home Screen ↔ Vocabulary / Statistics / Profile` (via bottom tabs)
- **Failure Case:**  
  - If AI audio fails to generate, show: *“Audio generation failed. Please try again.”*

<img width="250" alt="Home Screen" src="https://github.com/user-attachments/assets/e48ebc62-7202-433e-82c6-383daff2442c" />

---

## 7.4 Listening Screen
- **Functionality:**  
  Displays AI-generated audio and transcript. The currently read sentence is highlighted.  
  Users can tap words to view definitions and save them to their vocabulary list.
- **User Inputs:**  
  - Tap word → show definition pop-up  
  - Press “+” → save word  
  - Control buttons: play / pause / skip / rewind
- **Transitions:**  
  `Listening Screen → Vocabulary Screen` (when user switches tab)  
  `Listening Screen → Home Screen` (when session ends)
- **Failure Case:**  
  - If definition lookup fails, show: *“Unable to fetch word meaning. Please try again later.”*

<img width="360" alt="Listening Screen" src="https://github.com/user-attachments/assets/0e522cb6-f3d2-457d-ad1d-63a946b1a545" />

---

## 7.5 Vocabulary Screen
- **Functionality:**  
  Displays all words saved by the user, with definitions and example sentences.  
  Provides sorting and searching capabilities.
- **User Inputs:**  
  - Search bar (filter by keyword)  
  - Sort buttons: “A–Z”, “Newest”, “Oldest”
- **Transitions:**  
  `Vocabulary Screen ↔ Listening / Home / Statistics / Profile`
- **Failure Case:**  
  - If vocabulary data fails to load, show: *“Error loading vocabulary. Please refresh.”*

> _Feature not yet implemented._

---

## 7.6 Statistics Screen
- **Functionality:**  
  Displays learning progress, such as total study time, number of audios completed, and streak days.
- **User Inputs:**  
  - None (read-only display)
- **Transitions:**  
  `Statistics Screen ↔ Home / Vocabulary / Profile`
- **Failure Case:**  
  - If data unavailable, show: *“Unable to load statistics. Please reconnect.”*

<img width="250" alt="Statistics Screen" src="https://github.com/user-attachments/assets/38126bee-e21f-416b-869a-8b3f1f96b5e0" />

---

## 7.7 Profile Screen
- **Functionality:**  
  Displays user information (name, level, preferences) and access to settings such as log out or re-take level test.
- **User Inputs:**  
  - Buttons: “Edit Profile”, “Log Out”, “Re-take Level Test”
- **Transitions:**  
  `Profile Screen ↔ Home / Vocabulary / Statistics`
- **Failure Case:**  
  - If profile data fails to load, show: *“Failed to fetch profile information.”*

<img width="250" alt="Profile Screen" src="https://github.com/user-attachments/assets/646e12d0-6737-4c5e-9aac-e829a24eb397" />
