![alt](url)# LingoFit Project Documentation
AI시대에서 살아남고 싶은 컴공생 모임 (Team 4)

---

# 1. Document Revision History

| Version | Date | Description |
| :--- | :--- | :--- |
| **V 1.0** | 2025-10-05 | Initial version |
| **V 1.1** | 2025-10-18 | Iter.2 User Interface Requirements fix |
| **V 1.2** | 2025-10-18 | Iter.3 User Interface Requirements fix |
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
<img width="531" height="714" alt="image" src="https://github.com/user-attachments/assets/876d82c2-c68b-4ea0-b450-14a7d105de1e" />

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

<img width="250" alt="image" src="https://github.com/user-attachments/assets/9e152b1a-5aef-4eda-bc9a-6234e2d7fcce" />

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

<img width="250" alt="image" src="https://github.com/user-attachments/assets/a2066c12-6034-4f11-9987-f380e4b6b162" />

---

## 7.3 Initial user survey

### Survey Page 1 (Welcome & Instructions)
- **Functionality:** Welcomes the user to the LingoFit application and presents a brief overview of the survey's purpose.
- **User Inputs:** - Button: `계속하기` to proceed to the next survey page.
- **Failure Case:** - None.
- **Transitions:** `Login Page / Signup Page → Survey Page 1` / `Survey Page 1 → Survey Page 2`
<img width="250" alt="image" src="https://github.com/user-attachments/assets/695f0c5d-a56e-48a5-a13f-49a3c0736066" />



### Survey Page 2 (Listening Level Assessment)
- **Functionality:** Assesses the user's self-reported **English listening skill level**. Users select one option from five levels.
- **User Inputs:** - **Radio Buttons (5 options):** `초보자`, `기본 이해`, `일상 대화 가능`, `자연스러운 대화 가능`, `원어민 수준`
  - Button: `다음`
- **Failure Case:** - If no option is selected, show: *“레벨을 하나 선택해 주세요”*
- **Transitions:** `Survey Page 2 → Survey Page 3`
<img width="250 "alt="image" src="https://github.com/user-attachments/assets/1853bf54-b684-4d5a-86f9-4fe21c060f54" />

### Survey Page 4-8 (Actual Listening Test)
- **Functionality:** Presents a short, mandatory **Listening Test** to objectively gauge comprehension. Users listen to audio and rate their understanding with a slider.
- **User Inputs:** - Control buttons: **Play/Pause** for `Listening File 1`
  - **Slider:** To select the percentage of understanding
  - Button: `다음`
- **Failure Case:** - If audio fails to load, show: *“오디오 로딩에 실패했습니다. 네트워크 연결 상태가 좋지 않습니다 확인 후 다시 시도해 주세요”*
- **Transitions:** `Survey Page n → Survey Page n+1`
<img width="250" alt="image" src="https://github.com/user-attachments/assets/db648cba-3152-430f-87b5-2524153a1f60" />

### Survey Page 9 (Topic/Theme Preference)
- **Functionality:** Gathers the user's **preferred topics or themes** for their listening sessions. Users can select multiple options.
- **User Inputs:** - **Selection Chips (Multiple Choice):**
  - Button:`완료`
- **Failure Case:** - None.
- **Transitions:** `Survey Page 8 → Home Screen` (after saving preferences)
<img width="250" alt="image" src="https://github.com/user-attachments/assets/084e6d52-fd70-4e6a-9d64-45979b69946c" />
---

## 7.4 Home Screen
- **Functionality:**  
  Welcomes the user to the LingoFit application
- **User Inputs:**  
  - “계속하기” button to proceed to the next survey page.
- **Transitions:**  
  `Login Page / Signup Page → Listening Screen` (when “시작하기” pressed)  
  `Home Screen ↔ Vocabulary / Statistics / Profile` (via bottom tabs)
- **Failure Case:**  
  - If AI audio fails to generate, show: *“Audio generation failed. Please try again.”*

<img width="250" alt="image" src="https://github.com/user-attachments/assets/f84a447b-b577-4da7-b98c-be1a53c9e0a1" />
---

## 7.5 Listening Screen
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

<img width="250" alt="image" src="https://github.com/user-attachments/assets/e8407be9-75f5-40b6-9da0-367376265752" />
---

## 7.6 Vocabulary Screen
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

<img width="250" alt="image" src="https://github.com/user-attachments/assets/92be4c06-b89a-48ff-8c3d-db32e568d64c" />

---

## 7.7 Statistics Screen
- **Functionality:**  
  Displays learning progress, such as total study time, number of audios completed, and streak days.
- **User Inputs:**  
  - None (read-only display)
- **Transitions:**  
  `Statistics Screen ↔ Home / Vocabulary / Profile`
- **Failure Case:**  
  - If data unavailable, show: *“Unable to load statistics. Please reconnect.”*

<img width="250" alt="image" src="https://github.com/user-attachments/assets/6500f63d-7650-4554-8f07-1c342a3a22fe" />
---

## 7.8 Profile Screen
- **Functionality:**  
  Displays user information (name, level, preferences) and access to settings such as log out or re-take level test.
- **User Inputs:**  
  - Buttons: “Edit Profile”, “Log Out”, “Re-take Level Test”
- **Transitions:**  
  `Profile Screen ↔ Home / Vocabulary / Statistics`
- **Failure Case:**  
  - If profile data fails to load, show: *“Failed to fetch profile information.”*

<img width="250" alt="image" src="https://github.com/user-attachments/assets/153b76bb-4e4f-4ef8-968c-0e7de8ca183a" />