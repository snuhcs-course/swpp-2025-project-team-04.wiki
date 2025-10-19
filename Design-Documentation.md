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
| V 1.0 | 2025-10-05 | Initial version of the design documentation. |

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
<img width="2000" height="450" alt="아키텍처" src="https://github.com/user-attachments/assets/e142148d-5276-4046-aff9-aa3684cf81f8" />


On the EC2 instance, there are two main components: an API server and a MySQL database.
The API server is built using FastAPI inside a Docker container, and it will incorporate LangChain for the voice generation pipeline.
For audio generation, two external APIs will be used: the ElevenLabs API for TTS, and the OpenAI text generation API for script creation.
The generated audio will be stored in Amazon S3.

### 3.1.2 Design Pattern
<img width="1395" alt="Screenshot 2025-10-04 at 11 28 14 PM" src="https://github.com/user-attachments/assets/9383231e-a345-4364-b001-f8d75a79eac0" />

Our project adopted the Model View Controller(MVC) design pattern. The above MVC diagram shows the holistic overview of all the main components that are  used in our LingoFit.

## 3.2 Class Diagrams and Data Model

### 3.2.1 Front Class Diagram
<img width="670" height="682" alt="image" src="https://github.com/user-attachments/assets/38222524-844a-44c2-8a54-caddd76bc3d1" />

### 3.2.2 Backend Class Diagram
<img width="623" height="666" alt="image" src="https://github.com/user-attachments/assets/1a62e757-1aaf-4510-a797-a029ce4075b8" />



### 3.2.3 Entity Relationship Diagram (ERD)

<img width="1395" alt="junghoon_erd (3)" src="https://github.com/user-attachments/assets/5506b185-1104-43b7-b711-272549532d22" />

The Entity-Relationship Diagram (ERD) defines the data structure and relationships for the backend system, ensuring support for all functional requirements, from personalized content to progress tracking.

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
Get Survey Questions|User|GET|`/user/questions`|
Survey Submission|User|POST|`/user/survey`|
Audio generation (TTS)|Audio|POST|`/audio`
Get options of TTS |Audio|GET|`/audio/options`
Difficulty Feedback|Audio|POST|`/audio/feedback`
script Timestamp|Audio|GET|`/audio/timestamp`
Get vocab data|Vocabulary|GET|`/vocab/{word}`
Get my vocabulary List|Vocabulary|GET|`/vocab`
Add Vocabulary to list|Vocabulary|POST|`/vocab`
Delete Vocabulary|Vocabulary|DELETE|`/vocab`
|Daily Streak list|Stats|GET|`/stats/streak`|
|Current Level stat|Stats|GET|`/stats/level-info`|
|Total Listening Time|Stats|GET|`/stats/time`|
|Achievements|Stats|GET|`/stats/achievements`|
|Initial level|Personalization|POST|`/level-test`|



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

- Endpoint: **`/audio`**
- Type : `POST`
- Request header : `Authorization: bearer {token}`
- Request body

  ```json
  {
      "theme": "string",
      "mood": "string",
      "note": "string (e.g., 'US accent', 'female voice')"
  }
  ```
    
- Response body  (`200 OK`)

```json
  {
      "audio_url": "string",
      "timestamps": [
          {
              "word": "string",
              "start_time": 0.0,
              "end_time": 0.0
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

**4. Personalization**

**4-1) Initial level**

- Endpoint: **`/level-test`**
- Type : `POST`
- Request header : `Authorization: bearer {token}`
- Request body

  ```json
  {
    "tests": [
      {
        "script_id": "string",
        "understanding": 0-100
      }
    ]
  }
  ```
    
- Response body  (`200 OK`)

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

- Error responses
    - `INVALID_AUTH_HEADER`
    - `AUTH_TOKEN_EXPIRED`
    - `INVALID_TOKEN`
    - `INVALID_TOKEN_TYPE`
    - `USER_NOT_FOUND`
    - `LEVEL_TEST_SCRIPT_NOT_FOUND`


# 4. Testing Plan

## 4.1 Unit & Integration Testing

- **Backend (FastAPI):**  
  Using **pytest** for unit and integration tests.  
  - `pytest-asyncio` for async endpoint testing  
  - `httpx` for simulating API requests  
  - Focus: recommendation logic, user profile APIs, database operations

- **Frontend (React Native):**  
  Using **@testing-library/react-native** with **Jest** for component and screen testing.  
  - Mock API calls using **msw** or **fetch-mock**  
  - Focus: personalized feed rendering, playback and quiz interactions, navigation flow

---

## 4.2 Acceptance Testing

Acceptance testing will verify core user stories:

1. Personalized podcast recommendations  
2. Listening history tracking  
3. Vocabulary extraction and review  
4. Daily episode suggestions  
5. Learning progress dashboard  

Both **manual** and **automated** end-to-end tests will ensure the app meets user expectations.