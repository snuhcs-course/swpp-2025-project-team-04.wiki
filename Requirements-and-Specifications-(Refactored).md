# Requirements and Specifications

## 1. Document Revision History

| Version | Date | Description |
| :---: | :---: | :--- |
| **V 1.0** | 2025-10-05 | Initial version |
| **V 1.1** | 2025-10-18 | Iter.2 User Interface Requirements fix |
| **V 1.2** | 2025-11-02 | Iter.3 User Interface Requirements fix |
| **V 1.3** | 2025-11-16 | Iter.4 User Interface Requirements fix |

---

## 2. Project Abstract

### 2.1 Context
The landscape of **English education in South Korea** is shifting significantly, moving away from a traditional focus on grammar and reading comprehension toward **practical English communication skills**. This change is driven by the Ministry of Education's **2025 revised curriculum**, which formalizes the goal to strengthen communicative competence by increasing the weighting of **English speaking assessments** in schools. This national pivot is also evident in elite educational trends, such as the rise of one-on-one native speaker tutoring and English debate programs.

### 2.2 The LingoFit Solution
Capitalizing on two key facts—that **over 60% of students utilize online platforms** and that **AI-based personalized learning is rapidly expanding**—our application, **LingoFit**, directly addresses the need for foundational listening skills.

LingoFit provides:
* **AI-generated, personalized** English listening audios.
* Content **tailored** to the user's proficiency level and specific interests.
* A **low-pressure** method of practice.

By offering content that users can listen to daily and lightly (e.g., during commutes or short breaks), LingoFit uniquely focuses on improving **listening comprehension** in a non-intrusive way, directly supporting the national goal of achieving stronger overall communicative competence.

---

## 3. Customer Segments

### 3.1 General Audience
The general audience is the South Korean population seeking to improve English listening skills through flexible, low-pressure methods.

### 3.2 Specific Personas
* **Casual Learner:** Individuals who need foundational listening practice but lack dedicated time for intensive study due to academic demands. They seek a low-pressure, flexible tool to use during commutes, short breaks, or other daily "downtime" to strengthen basic comprehension.
* **Dedicated Learner:** Individuals committed to specific career advancement or preparing for international exams (TOEFL/IELTS). They require a highly relevant and effective tool for practicing industry-specific or high-level English listening after work.

---

## 4. Competitive Landscape

The following table compares LingoFit against key competitors based on core functional requirements.

| Feature | Duolingo Max | Babbel | Langua | Talkpal | LingoFit |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Listening-Focused Content** | $\Delta$ | X | X | X | O |
| **AI Personalization (Level)** | O | $\Delta$ | O | O | O |
| **AI Personalization (Interest)** | $\Delta$ | $\Delta$ | O | O | O |
| **Low-pressure (Passive Learning)** | $\Delta$ | X | X | X | O |
| **AI-generated Daily Audio** | X | X | X | X | O |

* **Key:** **O** (Fully Supported), **$\Delta$** (Partially Supported), **X** (Not Supported).

---

## 5. Functional Requirements (User Stories)

The following requirements are structured as User Stories to facilitate Acceptance Testing (UAT).

### 5.1 Personalized Audio Generation
| Role | Goal | Rationale |
| :--- | :--- | :--- |
| **As a learner** | I want to receive a new, **personalized AI-generated audio track daily** | so that my practice is consistently relevant to my level and interests. |

* **Acceptance Criteria:**
    * **Given** the user has set their level and interests,
    * **When** the user creates the audio (or logs in after the daily refresh),
    * **Then** a new audio track, suitable for their proficiency level and incorporating their chosen interests, should be available.

### 5.2 Level and Interest Customization
| Role | Goal | Rationale |
| :--- | :--- | :--- |
| **As a growing user** | I want to **easily change my saved level and interest settings** | so that the AI content adjusts to match my current skill growth and preferences. |

* **Acceptance Criteria:**
    * **Given** the user wants to have their levels rechecked,
    * **When** the user navigates to the “statistics” tab,
    * **Then** the user should be able to take the placement test they took at the beginning again to have their levels rechecked.

### 5.3 Interactive Transcript and Vocabulary Access
| Role | Goal | Rationale |
| :--- | :--- | :--- |
| **As a comprehension-focused user** | I want to **tap any word in the transcript for an instant definition** | so that I can quickly clarify vocabulary without breaking immersion. |

* **Acceptance Criteria:**
    * **Given** the interactive transcript is displayed,
    * **When** the user taps an unfamiliar word,
    * **Then** the audio should pause, and a pop-up should display the word's definition and a simple example sentence.

### 5.4 Vocabulary Saving and Review
| Role | Goal | Rationale |
| :--- | :--- | :--- |
| **As an active learner** | I want to save words from the transcript to a vocabulary list that includes the definition and the original sentence context | so that I can easily review and reinforce new words for better retention. |

* **Acceptance Criteria:**
    * **Given** the user is viewing the transcript and has tapped an unfamiliar word,
    * **When** the user selects the **"Save to Vocabulary"** option from the definition pop-up and then navigates to the Vocabulary Tab,
    * **Then** the word should be displayed in the list along with its definition and the exact sentence from the transcript where it appeared.

### 5.5 Progress Tracking
| Role | Goal | Rationale |
| :--- | :--- | :--- |
| **As a motivated user** | I want to view a dashboard showing my **total listening minutes and practice streak** | so that I can track my consistency and overall effort. |

* **Acceptance Criteria:**
    * **Given** the user completes audio tracks,
    * **When** the user views the progress dashboard,
    * **Then** their accumulated listening time should be displayed and their consecutive practice streak should be accurate.

---

## 6. Non-Functional Requirements

These requirements define the system's quality attributes and constraints.

| Requirement | Metric / Constraint | Rationale |
| :--- | :--- | :--- |
| **AI Audio Generation Latency** | Max **5 seconds** | Ensures a feeling of instant, reliable content availability for the user's daily session. |
| **Playback Responsiveness** | Max **100 milliseconds** | Supports passive, interruption-free listening, especially important during commutes or short breaks. |
| **Vocabulary Pop-up Latency** | Max **300 milliseconds** | Ensures vocabulary clarification is fast and minimally intrusive to the learning flow. |
| **AI Content Quality** | Grammatically correct & Natural synthesis | Prevents confusion, poor habit formation, and learner frustration, ensuring high-quality input. |

---

## 7. User Interface Requirements

### 7.1 Overall UI Flow
<img width="596" height="766" alt="image" src="https://github.com/user-attachments/assets/b20543fd-8b16-4e63-b067-f6bbe2ccfc82" />

**Global Failure Handling:**
To ensure system robustness, the following failure states must be handled gracefully:
* **Login/Signup Failure:** Display specific error messages (e.g., "Login failed. Please check your username or password.").
* **AI Generation Failure:** Display a pop-up: *"Audio generation failed. Please try again."* with a retry action.
* **Network Loss:** Automatically pause playback and display: *"Connection lost. Attempting to reconnect..."*

---

### 7.2 Authentication & Onboarding

#### 7.2.1 Login Page
* **Functionality:** Authentication via username/password.
* **Transitions:** `Login Page → Home Screen` (Success).
* **Failure Handling:** Invalid credentials or server timeout.
<img width="250" alt="image" src="https://github.com/user-attachments/assets/8d1f2ebd-c612-4cef-88aa-cd45cccc4736" />

#### 7.2.2 Signup Page
* **Functionality:** Account creation with password confirmation.
* **Failure Handling:** Checks for existing usernames and password mismatch.
<img width="250" alt="image" src="https://github.com/user-attachments/assets/dc7311fa-faf4-4ee0-9d00-7a56994f4513" />

#### 7.2.3 Initial Survey (Pages 1-9)
The survey serves as the primary data ingestion point for the Level Management System (LMS).
* **Flow:** Welcome → Self-Reported Level → Optional Listening Test (Pages 4-8) → Topic Preference.
* **Listening Test:** Users listen to audio and rate comprehension via slider. This establishes the baseline `lexical`, `syntactic`, and `speed` levels.
<img width="250" alt="image" src="https://github.com/user-attachments/assets/f785df94-a94f-444e-89a2-b26e717c9806" /> <img width="250" alt="image" src="https://github.com/user-attachments/assets/b7a377df-f508-4f6f-a1fc-56f20687bcfe" /> <img width="250" alt="image" src="https://github.com/user-attachments/assets/ecb482b1-fb52-47bb-92bf-89be4ff777a3" />

---

### 7.3 Core Features

#### 7.3.1 Home Screen
* **Functionality:** Dashboard entry point.
* **Action:** `Create My Audio` triggers the AI generation pipeline.
<img width="250" alt="image" src="https://github.com/user-attachments/assets/22423dc3-ed63-4c57-94d8-4bc0bfd2289a" />

#### 7.3.2 Listening Screen
* **Functionality:** Plays audio with synchronized, interactive transcripts.
* **Interactions:** Tapping a word pauses audio and opens the definition pop-up.
* **Failure Case:** *"Unable to fetch word meaning."*
<img width="250" alt="image" src="https://github.com/user-attachments/assets/4dc05c9d-42eb-4374-9a05-32010ea3bb00" /> <img width="250" alt="image" src="https://github.com/user-attachments/assets/0995db22-f79f-4b45-90c3-8290ee6e685c" />

#### 7.3.3 Feedback Screen
* **Functionality:** Appears post-session. Captures explicit user feedback to refine the LMS algorithm.
* **Inputs:** Difficulty rating (1-5).
<img width="250" alt="image" src="https://github.com/user-attachments/assets/7d018ede-d3b3-4897-bc68-585280f290f4" />

---

### 7.4 Supplementary Features

#### 7.4.1 Vocabulary Screen
* **Functionality:** Repository of saved words with context (definitions + source sentences).
* **Features:** Sorting (A-Z, Date) and Search.
<img width="250" alt="image" src="https://github.com/user-attachments/assets/4f8e47fa-85c9-49d7-a673-ed5e8b702260" />

#### 7.4.2 Statistics Screen
* **Functionality:** Visualizes learning progress (Streak, Level, Study Time).
* **Badges:** Gamification elements with detail views.
<img width="250" alt="image" src="https://github.com/user-attachments/assets/72089a39-57d3-4aac-90ae-f7b8c5eaa791" />

#### 7.4.3 Profile Screen
* **Functionality:** Account management (Password change, Logout, Account Deletion).
<img width="250" alt="image" src="https://github.com/user-attachments/assets/03bba8cc-8581-478b-b3c3-ecf0a5e917b7" />