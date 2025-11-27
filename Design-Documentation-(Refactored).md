# Design Document

## 1. Document Revision History

| Version | Date | Description |
| :---: | :---: | :--- |
| **V 1.0** | 2025-10-05 | Initial version of the design documentation. |
| **V 1.1** | 2025-10-18 | Iter.2 User Interface Requirements fix |
| **V 1.2** | 2025-11-02 | Iter.3 User Interface Requirements fix |
| **V 1.3** | 2025-11-16 | Iter.3 UI/UX and API Revisions After HE|

---

## 2. Development Strategy

### 2.1 Git Branch Strategy

<img width="861" height="548" alt="swpp4 drawio" src="https://github.com/user-attachments/assets/2ccd3247-11ae-431e-a264-63d692248e01" />

Our project follows a Git flow-inspired branching model to manage development and integration.

* **Main**: The definitive production-ready branch. It is divided by iterations, representing stable releases.
* **Dev**: The central development integration branch. All feature branches are merged here for integration testing before being considered for `main`.
* **Feature Branches**:
    * **dev-ai / ai/feat**: Integration and feature branches for AI/script generation.
    * **dev-backend / backend/feat**: Integration and feature branches for server-side logic.
    * **dev-frontend / frontend/feat**: Integration and feature branches for UI/UX.

---

## 3. System Architecture

### 3.1 High-Level Architecture
<img width="860" alt="high-level architecture" src="https://github.com/user-attachments/assets/397cbc1e-ad8e-4d43-82fd-6352fba62744" />

The system resides on an AWS EC2 instance containing two main components:
1.  **API Server:** Built using FastAPI inside a Docker container.
2.  **Database:** MySQL database for persistent storage.

**External Services:**
* **ElevenLabs API:** Used for high-quality Text-to-Speech (TTS) audio generation.
* **OpenAI API:** Used for script creation and contextual word generation (vocabulary features).
* **Amazon S3:** Stores the generated audio files.

### 3.2 CI/CD Pipeline
<img width="860" alt="cicd" src="https://github.com/user-attachments/assets/0d6e8410-f47d-469e-b2d4-1d455d7d8a4f" />

We automated the entire testing and deployment process using GitHub Actions.

* **Continuous Integration (CI):** Triggered when a pull request is created or merged into `dev-backend`. It runs unit and integration tests using `pytest` to ensure code reliability.
* **Continuous Deployment (CD):** Connects to the Amazon EC2 instance via SSH, pulls the latest code, builds a new Docker image, and deploys the FastAPI container. This ensures seamless backend updates at `52.78.135.45:3000`.

### 3.3 Design Pattern (MVC)
<img width="860" alt="Screenshot 2025-10-04 at 11 28 14 PM" src="https://github.com/user-attachments/assets/9383231e-a345-4364-b001-f8d75a79eac0" />

Our project adopts the **Model-View-Controller (MVC)** design pattern. The diagram above illustrates the holistic overview of the main components used in LingoFit, ensuring separation of concerns between data handling, business logic, and user interface.

---

## 4. Data Design

### 4.1 Class Diagrams

**Frontend Class Diagram**
<img width="660" height="682" alt="image" src="https://github.com/user-attachments/assets/38222524-844a-44c2-8a54-caddd76bc3d1" />

**Backend Class Diagram**
<img width="660" height="666" alt="image" src="https://github.com/user-attachments/assets/1a62e757-1aaf-4510-a797-a029ce4075b8" />

### 4.2 Entity Relationship Diagram (ERD)

<img width="1060" alt="junghoon_erd (3)" src="https://github.com/user-attachments/assets/02dc8a8a-bb1f-4643-972f-7cd0465683a5" />

### 4.3 Entity Explanation

* **User:** Stores account info (auth, nickname) and CEFR level metadata (Lexical, Syntactic, Speed). Tracks confidence scores and timestamps.
* **GeneratedContent:** Metadata for AI-generated materials (Script text, Audio S3 URL, Topic, Mood). Links to User.
* **LevelTestScript:** Pre-defined CEFR-aligned scripts used for the initial level evaluation.
* **UserLevelHistory:** Logs historical progression of a user’s CEFR evaluations for analytics.
* **VocabEntry:** Personalized vocabulary items (Word, Meaning, Example Sentence) saved by the user.
* **UserAudioInteractions:** Tracks implicit feedback (Pauses, Rewinds) to analyze engagement and difficulty.

---

## 5. API Specification

### 5.1 Endpoint List

| Endpoint | Domain | Method | URL |
| :--- | :--- | :--- | :--- |
| Sign up | Auth | POST | `/auth/signup` |
| Login | Auth | POST | `/auth/login` |
| Access Token refresh | Auth | POST | `/auth/refresh/access` |
| Account Deletion | Auth | DELETE | `/auth/delete-account` |
| Get my profile data | User | GET | `/user/me` |
| Update my Profile | User | POST | `/user/me` |
| Get Initial Survey Audios | Survey | GET | `/api/v1/initial-survey/{level}/{number}` |
| Generate audio content | Audio | POST | `/audio/generate` |
| Search word meaning | Vocabulary | GET | `/vocabs/{generated_content_id}/sentences/{index}?word={word}` |
| Add word to vocab list | Vocabulary | POST | `/vocabs/{generated_content_id}/sentences/{index}` |
| Get user's vocab list | Vocabulary | GET | `/vocabs/me` |
| Delete Vocabulary | Vocabulary | DELETE | `/vocab/me` |
| Get My Stats | Stats | GET | `/stats` |
| Initial level | Level System | POST | `/manual-level` |
| Initial level (No Test) | Level System | POST | `/level-test` |
| Update level | Level System | POST | `/session-feedback` |

### 5.2 Structured Error Responses
We use a standardized JSON body for exception handling to ensure consistent client-side parsing.

```json
{
  "status_code": "status_code",
  "custom_code": "CUSTOM_CODE_FOR_FRONTEND",
  "detail": "detail of error custom_code"
}
```

**Common Error Codes:**

* `400 USERNAME_EXISTS`
* `401 INVALID_CREDENTIALS`
* `401 AUTH_TOKEN_EXPIRED`
* `404 USER_NOT_FOUND`
* `503 SCRIPT_GENERATION_FAILED`

## 5.3 Endpoint Details

### 1. Authentication

* **POST /auth/signup:** Registers a new user. Returns Access/Refresh tokens.
* **POST /auth/login:** Authenticates user. Returns Access/Refresh tokens.
* **DELETE /auth/delete-account:** Permanently removes user data.

### 2. User Profile

* **GET /user/me:** Retrieves profile including current Lexical, Syntactic, and Speed levels.

### 3. Audio Generation

* **POST /audio/generate:** Triggers the AI pipeline.
    * **Body:** `{"theme": "string", "mood": "string"}`
    * **Response:** Returns `generated_content_id`, `audio_url`, and timestamped `sentences`.

### 4. Level Management

* **POST /level-test:** Submits initial survey results.
* **POST /session-feedback:** Submits implicit (pauses, rewinds) and explicit (difficulty rating) feedback to update user levels.
    * **Response:** Returns level deltas (e.g., `{"lexical_level_delta": 0.5, ...}`).

### 5. Vocabulary

* **GET /vocabs/...:** Contextual lookup using OpenAI to find the meaning of a word *within specific sentence context*.
* **POST /vocabs/...:** Saves the word, meaning, and source sentence to the user's list.

### 6. Statistics

* **GET /stats:** Returns streak data, current CEFR levels, total listening minutes, and achievements.

## 6. Quality Assurance & Testing

### 6.1 Unit & Integration Testing

**Backend (FastAPI)**

**Strategy:** We enforce a strict separation between `unit tests` (isolated components) and `integration tests` (full workflows like Auth -> DB -> Token).

* **Tools:** `pytest`, `pytest-asyncio`, `httpx`, `Codecov`.
* **Coverage Goal:** >90%.
* **Focus:** Level management logic, Content Generation Pipeline, Utils.

<img width="1263" height="571" alt="Testing Strategy" src="https://www.google.com/search?q=https://github.com/user-attachments/assets/ee806226-e4e0-4d65-8f6c-cc1f8e20c179" />
<img width="805" height="804" alt="Backend Coverage" src="https://www.google.com/search?q=https://github.com/user-attachments/assets/a0938a35-1291-4686-b679-0a6f7b204e55" />

**Frontend (React Native)**

**Strategy:** We utilize component-driven testing. Tests are located in `__tests__` directories co-located with components.

* **Tools:** `Jest` (jest-expo), `React Testing Library`, `React Test Renderer`.
* **Coverage Goal:** >80%.
* **Focus:** UI Components (Buttons, Sliders), User Interactions, Navigation Flows.

<img width="805" height="805" alt="Frontend Coverage" src="https://www.google.com/search?q=https://github.com/user-attachments/assets/d5d20c0d-d9a1-4a7c-a1b6-57957da87791" />

### 6.2 Acceptance Testing

Acceptance testing validates the core user stories:

1. Personalized podcast recommendations.
2. Listening history tracking.
3. Vocabulary extraction and review.
4. Daily episode suggestions.
5. Learning progress dashboard.

## 7. Technical Retrospective (Failure Report)

*(Place Holder. 조교님 instruction: 기술적으로 노력한 게 많은데 못 쓰게 된 팀들은 Failure report를 따로 작성해서, 직접 구현한 파이프라인이 뭐가 잘됐고 실제 적용한 기술과 뭐가 다른지를 자세히 써주시면 좋습니다.)*