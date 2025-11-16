# Project: LingoFit

---

## Table of Contents

1. [Document Revision History](#1-document-revision-history)  
2. [System Design](#2-system-design)  
    2.1. [System Architecture](#21-system-architecture)  
    &nbsp;&nbsp;&nbsp;&nbsp;2.1.1. [High-Level Architecture](#211-high-level-architecture)  
    &nbsp;&nbsp;&nbsp;&nbsp;2.1.2. [Design Pattern](#212-design-pattern)  
    2.2. [Class Diagrams and Data Model](#22-class-diagrams-and-data-model)  
    &nbsp;&nbsp;&nbsp;&nbsp;2.2.1. [Front Class Diagram](#221-front-class-diagram)  
    &nbsp;&nbsp;&nbsp;&nbsp;2.2.2. [Backend Class Diagram](#222-backend-class-diagram)  
    &nbsp;&nbsp;&nbsp;&nbsp;2.2.3. [Entity Relationship Diagram (ERD)](#223-entity-relationship-diagram-erd)  
    2.3. [Implementation Details](#23-implementation-details)  
    &nbsp;&nbsp;&nbsp;&nbsp;2.3.1. [Frontend](#231-frontend)  
    &nbsp;&nbsp;&nbsp;&nbsp;2.3.2. [Backend](#232-backend)
---

# 1. Document Revision History

| Version | Date | Description |
| :---: | :---: | :--- |
| **V 1.0** | 2025-10-05 | Initial version of the design documentation. |
| **V 1.1** | 2025-10-18 | Iter.2 User Interface Requirements fix |
| **V 1.2** | 2025-11-02 | Iter.3 User Interface Requirements fix |
| **V 1.3** | 2025-11-16 | Iter.3 UI/UX and API Revisions After HE|

---

# 2. Git Branch Strategy

<img width="861" height="548" alt="swpp4 drawio" src="https://github.com/user-attachments/assets/2ccd3247-11ae-431e-a264-63d692248e01" />

Our project follows a Git flow-inspired branching model to manage development and integration.
* **Main**: The definitive production-ready branch. It is divided by iterations, representing stable releases.
* **Dev**: The central development integration branch. All feature branches are merged here for integration testing before being considered for `main`.
* **dev-ai**: The integration branch for all AI and script generation-related features.
    * **ai/feat**: Small, independent, temporary branches for developing a single AI-related feature. Merged into `dev-ai`.
* **dev-backend**: The integration branch for all backend-related features.
    * **backend/feat**: Small, independent, temporary branches for developing a single backend feature. Merged into `dev-backend`.
* **dev-frontend**: The integration branch for all frontend-related features.
    * **frontend/feat**: Small, independent, temporary branches for developing a single frontend feature. Merged into `dev-frontend`.
---

# 3. System Design

## 3.1 System Architecture

### 3.1.1. High-Level Architecture
<img width="860" alt="high-level architecture" src="https://github.com/user-attachments/assets/397cbc1e-ad8e-4d43-82fd-6352fba62744" />


On the EC2 instance, there are two main components: an API server and a MySQL database. The API server is built using FastAPI inside a Docker container. For audio generation, two external APIs are used: the ElevenLabs API for TTS, and the OpenAI text generation API for both script creation and contextual word generation for the vocabulary feature. The generated audio files are stored in Amazon S3.

### 3.1.2 CI&CD
<img width="860" alt="cicd" src="https://github.com/user-attachments/assets/0d6e8410-f47d-469e-b2d4-1d455d7d8a4f" />


We automated the entire testing and deployment process using GitHub Actions.
When a pull request is created or merged into the dev-backend branch, the CI workflow is triggered automatically to run unit and integration tests using pytest, ensuring code reliability before deployment.

For the CD pipeline, the workflow connects to the Amazon EC2 instance via SSH, pulls the latest code from GitHub, and builds a new Docker image. The updated image is then deployed as a FastAPI container, enabling seamless backend updates without manual intervention.

This CI/CD setup ensures continuous testing, integration, and automated deployment for the backend server hosted at `52.78.135.45:3000.`

### 3.1.3 Design Pattern
<img width="860" alt="Screenshot 2025-10-04 at 11 28 14 PM" src="https://github.com/user-attachments/assets/9383231e-a345-4364-b001-f8d75a79eac0" />

Our project adopted the Model View Controller(MVC) design pattern. The above MVC diagram shows the holistic overview of all the main components that are  used in our LingoFit.

## 3.2 Class Diagrams and Data Model

### 3.2.1 Front Class Diagram
<img width="660" height="682" alt="image" src="https://github.com/user-attachments/assets/38222524-844a-44c2-8a54-caddd76bc3d1" />

### 3.2.2 Backend Class Diagram
<img width="660" height="666" alt="image" src="https://github.com/user-attachments/assets/1a62e757-1aaf-4510-a797-a029ce4075b8" />



### 3.2.3 Entity Relationship Diagram (ERD) and Entity Explanation

<img width="1060" alt="junghoon_erd (3)" src="https://github.com/user-attachments/assets/02dc8a8a-bb1f-4643-972f-7cd0465683a5" />

🧑 **User**
Stores user account information, authentication data, and CEFR level metadata.
Each record represents an individual user with login credentials, nickname, and current CEFR proficiency level.
Also tracks level score, confidence score from the LLM, and timestamps for level updates or initial test completion.

🎧 **GeneratedContent**
Contains metadata for AI-generated learning materials such as scripts and audio files.
Each record links to a user, topic, mood, and optional interaction.
It stores both the generated text and audio URL, along with raw API responses and contextual vocabulary data in JSON format.

📜 **LevelTestScript**
Represents CEFR-aligned test scripts used for level evaluation.
Each script corresponds to a specific CEFR target level and contains the transcript text used for listening or reading assessments.

📊 **UserLevelHistory**
Logs the historical progression of a user’s CEFR level evaluations.
Each entry records the level determined, model confidence, score, and understanding statistics for performance tracking over time.

📚 **VocabEntry**
Stores user-specific vocabulary items collected or generated through AI content.
Includes words, example sentences, meanings, and optional TTS audio references, enabling personalized vocabulary learning.

🎭 **Moods**
Defines available emotional tones or moods (e.g., calm, joyful, serious) that can be associated with generated content.

🗂️ **Topics**
Represents thematic categories such as travel, work, or daily life.

🎙️ **UserAudioInteractions**
Tracks users’ listening or interaction history with generated audio content.
Includes difficulty feedback and timestamps to analyze engagement and comprehension trends.

## 3.3 Implementation Details

###  API
(This will be updated throughout the project period.)
####  Endpoint list
|Endpoint|Domain|Method|URL|
|:---|:---|:---|:---|
|Sign up|Auth|POST|`/auth/signup`|
|Login|Auth|POST|`/auth/login`|
|Access Token refresh|Auth|POST|`/auth/refresh/access`|
|Account Deletion|Auth|DELETE|`/auth/delete-account`|
|Get my profile data|User|GET|`/user/me`|
|Update my Profile |User|POST|`/user/me`|
Get Initial Survey Audios|Survey|GET|`/api/v1/initial-survey/{level}/{number}`|
Generate audio content (ElevenLabs) | Audio | POST | `/audio/generate`
Search word meaning in sentence (tab click) | Vocabulary | GET | `/vocabs/{generated_content_id}/sentences/{index}?word={word}`
Add selected word to vocabulary list | Vocabulary | POST | `/vocabs/{generated_content_id}/sentences/{index}`
Get user’s vocabulary list | Vocabulary | GET | `/vocabs/me`
Delete Vocabulary|Vocabulary|DELETE|`/vocab/me`
|Get My Stats|Stats|GET|`/stats`|
|Initial level|Level Management|POST|`/level-test`|
|Initial level with out Test|Level Management|POST|`/manual-level`|
|Update level|Level Management|POST|`/session-feedback`|



#### Structured error response list
We have structured the response body for exception cases in our FastAPI server. This ensures that all error responses follow a consistent format, making them predictable and easy to handle across clients.
example
```json
{
  "status_code": "status_code",
  "custom_code": "CUSTOM_CODE_FOR_FRONTEND",
  "detail": "detail of error custom_code"
}
```
| status_code | custom_code             | detail                                                                               |
| ----------- | ----------------------- | ------------------------------------------------------------------------------------ |
| 400         | USERNAME_EXISTS         | Username already exists.                                                             |
| 401         | INVALID_CREDENTIALS     | Invalid username or password                                                         |
| 401         | AUTH_TOKEN_EXPIRED      | Authentication token has expired.                                                    |
| 401         | INVALID_TOKEN           | Token is invalid                                                                     |
| 401         | INVALID_TOKEN_TYPE      | Invalid token type                                                                   |
| 401         | INVALID_AUTH_HEADER     | Invalid authorization header                                                         |
| 404         | USER_NOT_FOUND          | The requested user does not exist.                                                   |
| 422         | INVALID_USERNAME_FORMAT | Username must be 6~16 characters long and contain only letters and numbers           |
| 422         | INVALID_PASSWORD_FORMAT | Password must be 8~32 characters long and include at least one letter and one number |
| 500         | ACCOUNT_DELETION_FAILED | Server failed to delete account                                                      |
| 503         | SCRIPT_GENERATION_FAILED | Failed to generate script from external API.                                        |
| 503         | TTS_GENERATION_FAILED | Failed to generate audio from external API.                                            |



#### Endpoint details

**1. Auth**

**1-1) Sign up**

- Endpoint: **`/auth/signup`**
- Type : `POST`
- Request body
    
    ```json
    {
        "username": "string",
        "password": "string"
    }
    ```
    
- Response body  (`200 OK`)
        
    ```json
    {
        "access_token": "string",
        "refresh_token": "string"
    }
    ```

- Error responses
    - `USERNAME_EXISTS`

**1-2) Login**

- Endpoint: **`/auth/login`**
- Type : `POST`
- Request body
    
    ```json
    {
        "username": "string",
        "password": "string"
    }
    ```
    
- Response body  (`200 OK`)
        
    ```json
    {
        "access_token": "string",
        "refresh_token": "string"
    }
    ```

- Error responses
    - `INVALID_CREDENTIALS`
    - `USER_NOT_FOUND`

**1-3) Access token refresh**

- Endpoint: **`/auth/refresh/access`**
- Type : `POST`
- Request body
    
    ```json
    {
        "refresh_token": "string"
    }
    ```
    
- Response body  (`200 OK`)
        
    ```json
    {
        "access_token": "string"
    }
    ```

- Error responses
    - `AUTH_TOKEN_EXPIRED`
    - `INVALID_TOKEN`
    - `INVALID_TOKEN_TYPE`
    - `USER_NOT_FOUND`


**1-4) Account deletion**

- Endpoint: **`/auth/delete-account`**
- Type : `DELETE`
- Request header : `Authorization: bearer {token}`
- Request body
    
    ```json
    {}
    ```
    
- Response body  (`200 OK`)
        
    ```json
    {
        "message": "string"
    }
    ```

- Error responses
    - `INVALID_AUTH_HEADER`
    - `AUTH_TOKEN_EXPIRED`
    - `INVALID_TOKEN`
    - `INVALID_TOKEN_TYPE`
    - `USER_NOT_FOUND`

**2. User**

**2-1) Get My Profile**

- Endpoint: **`/user/me`**
- Type : `GET`
- Request header : `Authorization: bearer {token}`
- Request body
    
    ```
    {}
    ```
    
- Response body  (`200 OK`)
        
    ```json
    {
        "id": 0,
        "username": "string",
        "nickname": "string"
    }
    ```

- Error responses
    - `INVALID_AUTH_HEADER`
    - `AUTH_TOKEN_EXPIRED`
    - `INVALID_TOKEN`
    - `INVALID_TOKEN_TYPE`
    - `USER_NOT_FOUND`

**3. Audio**

**3-1) Audio Generation**

- Endpoint: **`/audio/generate`**
- Type : `POST`
- Request header : `Authorization: bearer {token}`
- Request body

```json
  {
      "theme": "string",
      "mood": "string",
  }
```
    
- Response body  (`200 OK`)


```json
{
  "generated_content_id": "int",
  "title": "string",
  "audio_url": "string",
  "sentences": [
    {
      "id": "int",
      "start_time": "float",
      "text": "string"
    }
  ]
}

```



- Error responses
    - `INVALID_AUTH_HEADER`
    - `AUTH_TOKEN_EXPIRED`
    - `INVALID_TOKEN`
    - `INVALID_TOKEN_TYPE`
    - `USER_NOT_FOUND`
    - `SCRIPT_GENERATION_FAILED`
    - `TTS_GENERATION_FAILED`

**4. Level Management**

**4-1) Initial Level Evaluation**
- **Endpoint:** `POST /level-management/level-test`  
- **Type:** `POST`  
- **Request Header:** `Authorization: Bearer {token}`  
- **Request Body:**
  ```json
  {
    "tests": [
      {
        "script_id": "string | optional",
        "generated_content_id": "string | optional",
        "understanding": 0-100
      }
    ]
  }
  ```
  - Each item must include **either** `script_id` **or** `generated_content_id`.  
  - Both provided or both omitted → **validation error**.  
  - Up to **15 items** can be included.  

- **Response Body (`200 OK`):**
  ```json
  {
    "level": "A1|A2|B1|B2|C1|C2",
    "level_description": "string",
    "scores": {
      "level_score": 0-100,
      "llm_confidence": 0-100
    },
    "rationale": "string",
    "updated_at": "ISO8601 datetime"
  }
  ```
- **Error Responses:**  
  - `INVALID_AUTH_HEADER`  
  - `AUTH_TOKEN_EXPIRED`  
  - `INVALID_TOKEN`  
  - `INVALID_TOKEN_TYPE`  
  - `USER_NOT_FOUND`  
  - `LEVEL_TEST_SCRIPT_NOT_FOUND`  

---

**4-2) Session Feedback Evaluation**
- **Endpoint:** `POST /level-management/session-feedback`  
- **Type:** `POST`  
- **Request Header:** `Authorization: Bearer {token}`  
- **Request Body:**
  ```json
  {
    "tests": [
      {
        "script_id": "string | optional",
        "generated_content_id": "string | optional",
        "understanding": 0-100
      }
    ]
  }
  ```
  - Same validation rules as `/level-test`.  
  - If `generated_content_id` is provided but not found → **GENERATED_CONTENT_NOT_FOUND**.  
- **Response Body (`200 OK`):**
  ```json
  {
    "level": "A1|A2|B1|B2|C1|C2",
    "level_description": "string",
    "scores": {
      "level_score": 0-100,
      "llm_confidence": 0-100
    },
    "rationale": "string",
    "updated_at": "ISO8601 datetime"
  }
  ```
- **Error Responses:**  
  - `INVALID_AUTH_HEADER`  
  - `AUTH_TOKEN_EXPIRED`  
  - `INVALID_TOKEN`  
  - `INVALID_TOKEN_TYPE`  
  - `USER_NOT_FOUND`  
  - `LEVEL_TEST_SCRIPT_NOT_FOUND`  
  - `GENERATED_CONTENT_NOT_FOUND`  

---

**4-3) Manual Level Assignment**
- **Endpoint:** `POST /level-management/manual-level`  
- **Type:** `POST`  
- **Request Header:** `Authorization: Bearer {token}`  
- **Request Body:**
  ```json
  {
    "level": "A1|A2|B1|B2|C1|C2"
  }
  ```
- **Response Body (`200 OK`):**
  ```json
  {
    "level": "A1|A2|B1|B2|C1|C2",
    "level_description": "string",
    "updated_at": "ISO8601 datetime"
  }
  ```
- **Error Responses:**  
  - `INVALID_AUTH_HEADER`  
  - `AUTH_TOKEN_EXPIRED`  
  - `INVALID_TOKEN`  
  - `INVALID_TOKEN_TYPE`  
  - `USER_NOT_FOUND`  

---


**5. Vocabulary**

**5-1) search contextual word's meaning**

- Endpoint: **`/vocabs/{generated_content_id}/sentences/{index}?word={word}`**
- Type : `GET`
- Request header : `Authorization: bearer {token}` 
- Response body  (`200 OK`)

```json
 {
    "word": "string",
    "part of speech": "string",
    "meaning": "string"
}
```

- Error responses
    - `AUTH_TOKEN_EXPIRED`
    - `INVALID_TOKEN`
    - `INVALID_TOKEN_TYPE`
    - `USER_NOT_FOUND`
    - `SENTENCE_INDEX_OUT_OF_RANGE`
    - `WORD_NOT_FOUND_IN_SENTENCE`
    - `OPEN_AI_API_ERROR`


 
**5-2) add vocab**

- Endpoint: **`/vocabs/{generated_content_id}/sentences/{index}`**
- Type : `POST`
- Request header : `Authorization: bearer {token}`
- Request body
```json
{
  "word": "string"
}
```

  
- Response (`201 OK`)


- Error responses
    - `AUTH_TOKEN_EXPIRED`
    - `INVALID_TOKEN`
    - `INVALID_TOKEN_TYPE`
    - `USER_NOT_FOUND`
    - `GENERATED_CONTENT_NOT_FOUND`
    - `SENTENCE_INDEX_OUT_OF_RANGE`
    - `WORD_NOT_FOUND_IN_SENTENCE`
    - `WORD_ALREADY_EXISTS`
    - `VOCAB_SAVE_FAILED`


**5-3) get vocab list**

- Endpoint: **`/vocabs/me`**
- Type : `GET`
- Request header : `Authorization: bearer {token}`
- Response body  (`200 OK`)

```json
[
  {
    "id": "int",
    "word": "string",
    "example_sentence": "string",
    "example_sentence_url": "string",
    "pos": "string",
    "meaning": "string"
  } 
]
```

- Error responses
    - `AUTH_TOKEN_EXPIRED`
    - `INVALID_TOKEN`
    - `INVALID_TOKEN_TYPE`
    - `USER_NOT_FOUND`
    - `NO_VOCAB_ENTRIES_FOUND`
    - `DATABASE_CONNECTION_ERROR`


**6. Stats**

**6-1) User Statistics**
- **Endpoint:** `GET /stats`  
- **Type:** `GET`  
- **Request Header:** `Authorization: Bearer {token}`  
- **Request Body:** *None*  
- **Response Body (`200 OK`):**
  ```json
  {
    "streak": {
      "daily_minutes": [0, 0, 0, 0, 0, 0, 0],
      "weekly_total_minutes": 0,
      "consecutive_days": 0
    },
    "current_level": {
      "level": "A1|A2|B1|B2|C1|C2",
      "level_score": 0-100,
      "llm_confidence": 0-100,
      "updated_at": "ISO8601 datetime"
    },
    "total_time_spent_minutes": 0,
    "achievements": [
      {
        "code": "STRING",
        "name": "string",
        "description": "string",
        "category": "milestone|streak|skill|etc",
        "achieved": true,
        "achieved_at": "ISO8601 datetime | null"
      }
    ]
  }
  ```
- **Error Responses:**  
  - `INVALID_AUTH_HEADER`  
  - `AUTH_TOKEN_EXPIRED`  
  - `INVALID_TOKEN`  
  - `INVALID_TOKEN_TYPE`  
  - `USER_NOT_FOUND`




# 4. Testing Plan

## 4.1 Unit & Integration Testing

**Backend (FastAPI):**  
- **Test Strategy**
    - Our project adopts a structured testing strategy with a clear separation between `unit tests` and `integration tests`, ensuring both isolated reliability and end-to-end system validation. Unit tests, located under tests/unit, focus on verifying individual components without external dependencies—for example, testing authentication logic or TTS text-processing functions independently. In contrast, integration tests under tests/integration validate complete workflows that span multiple modules, such as the authentication sequence from signup to token refresh, involving database interactions, token management, and HTTP endpoints. This organization ensures that each module functions correctly on its own while also confirming that all parts of the backend operate seamlessly together in real-world scenarios.

<img width="1263" height="571" alt="스크린샷 2025-11-02 오후 10 04 30" src="https://github.com/user-attachments/assets/ee806226-e4e0-4d65-8f6c-cc1f8e20c179" />


- **Testing tools and main library**
    - Using `pytest` for unit and integration tests.  
    - `pytest-asyncio` for async endpoint testing  
    - `httpx` for simulating API requests  
- **Test Focus**
    - level management logic, and Content Generation Pipeline and related Util functions
- **coverage goal**
    - We aim to achieve over **90% code coverage** across all backend modules to ensure robust code quality and maintainability.
Using pytest’s built-in coverage tools, we measure coverage at both the file and function level, identifying untested lines and improving test completeness (currently 71%). To automate this process and provide continuous visibility, we integrated **Codecov**, a third-party coverage tracking service, directly into our GitHub workflow.

<img width="805" height="804" alt="image" src="https://github.com/user-attachments/assets/a0938a35-1291-4686-b679-0a6f7b204e55" />



**Frontend (React Native):**  
- **Test Strategy**
    - Our project adopts a component-driven testing strategy with a focus on UI reliability and user interaction validation. Tests are organized under component-specific __tests__ directories (e.g. components/audio/__tests__, components/home/__tests__), following React Testing Library best practices to test components from the user's perspective. Currently, unit tests verify individual UI components in isolation—for example, testing button click handlers, slider value changes, and audio playback controls independently. As we expand coverage, we plan to add integration tests for complete user flows, such as the initial survey workflow (level selection → audio testing → topic selection) and the audio generation pipeline (theme/mood selection → API call → player navigation), involving API interactions via react-query hooks, state management, and screen navigation through expo-router.

- **Testing tools and main library**
  - Jest with jest-expo preset for running tests in React Native
  environment
  - React Testing Library (@testing-library/react-native) for
  component testing with user-centric queries
  - @testing-library/jest-native for additional React Native-specific
   matchers
  - React Test Renderer for snapshot testing capabilities
  - jest-expo transformers for handling Expo-specific modules and
  assets

- **Test Focus**
  - UI Components: Button interactions, chip selectors, sliders,
  audio controls
  - User Interactions: Click handlers, form inputs, navigation flows,
   disabled states
  - Component Rendering: Correct props handling, conditional
  rendering, style applications
  - Accessibility: Text labels, button states, user feedback elements

- **coverage goal**
  - We aim to achieve over 80-90% code coverage across all frontend modules to ensure robust code quality and maintainability. Using Jest's built-in coverage tools, we measure coverage at both statement, branch, function, and line levels, identifying untested code paths and improving test completeness (currently 20%). To automate this process and provide continuous visibility, we integrated Codecov, a third-party coverage tracking service, directly into our GitHub Actions workflow. Coverage reports are generated on every push to main and dev-frontend branches, as well as on all pull requests targeting these branches, ensuring that code quality standards are maintained throughout development.

<img width="805" height="805" alt="image" src="https://github.com/user-attachments/assets/d5d20c0d-d9a1-4a7c-a1b6-57957da87791" />

---

## 4.2 Acceptance Testing

Acceptance testing will verify core user stories:

1. Personalized podcast recommendations  
2. Listening history tracking  
3. Vocabulary extraction and review  
4. Daily episode suggestions  
5. Learning progress dashboard  

Both **manual** and **automated** end-to-end tests will ensure the app meets user expectations.