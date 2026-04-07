# UML Wiki: Static, Structural, and Dynamic Views

This wiki documents the system design of JobEasy V2 using five core UML artifacts:

1. Class Diagram
2. Use Case Diagram
3. Sequence Diagram
4. Component Diagram
5. Collaboration (Communication) Diagram

It is organized so stakeholders can understand both implementation and value.

---

## 0) Coverage Map (Static, Structural, Dynamic)

| Diagram | Primary Nature | What It Explains |
|---|---|---|
| Class Diagram | Static + Structural | Data model and key object relationships |
| Use Case Diagram | Static (behavioral intent) | User goals and system responsibilities |
| Sequence Diagram | Dynamic | Time-ordered interactions in a real flow |
| Component Diagram | Structural | Deployable/logical modules and dependencies |
| Collaboration Diagram | Dynamic + Structural | Interaction network and message responsibility |

---

## 1) Class Diagram

### Diagram

```mermaid
classDiagram
    class User {
      +Int id
      +String email
      +String password
      +DateTime createdAt
      +DateTime updatedAt
    }

    class Job {
      +Int id
      +String role
      +String company
      +String Experience
      +DateTime createdAt
      +DateTime updatedAt
    }

    class Skill {
      +Int id
      +String name
      +DateTime createdAt
      +DateTime updatedAt
    }

    class ResumeProfile {
      +String Skills
      +String Experience
    }

    class MatchResult {
      +Int jobId
      +Int matchedSkills
      +Int totalJobSkills
      +Int matchPercent
    }

    Job "*" -- "*" Skill : has
    ResumeProfile ..> Skill : contains/normalized-to
    MatchResult ..> Job : scores
    MatchResult ..> ResumeProfile : generated-from
    User ..> ResumeProfile : submits
```

### Purpose

- Defines core domain entities (`User`, `Job`, `Skill`) and conceptual matching models (`ResumeProfile`, `MatchResult`).
- Clarifies key relationship semantics, especially many-to-many between jobs and skills.
- Gives backend and frontend teams one shared vocabulary.

### Fruitfulness

- Reduces schema misunderstandings during feature implementation.
- Speeds onboarding by showing what data exists and why.
- Makes migration and query design safer because relationships are explicit.

---

## 2) Use Case Diagram

### Diagram

```mermaid
flowchart LR
    user[Job Seeker]
    admin[Data Maintainer]
    google[Google OAuth]

    subgraph JobEasyV2[JobEasy V2 System]
      UC1((Sign Up / Log In))
      UC2((Upload Resume))
      UC3((Enter Skills & Experience Manually))
      UC4((Parse Resume Text))
      UC5((Generate Job Recommendations))
      UC6((Search/Filter Recommended Jobs))
      UC7((Scrape External Jobs))
      UC8((Ingest Jobs to Database))
    end

    user --> UC1
    user --> UC2
    user --> UC3
    user --> UC5
    user --> UC6

    UC2 --> UC4
    UC3 --> UC5
    UC4 --> UC5

    google --> UC1
    admin --> UC7
    admin --> UC8
    UC7 --> UC8
```

### Purpose

- Captures what each actor expects from the system, without implementation noise.
- Shows major business capabilities: authentication, resume handling, recommendations, and data pipeline maintenance.

### Fruitfulness

- Helps product owners validate functional completeness quickly.
- Provides a clear scope boundary for MVP vs future features.
- Useful for test planning since each use case can map to acceptance criteria.

---

## 3) Sequence Diagram

### Diagram (Resume Upload -> Recommendation)

```mermaid
sequenceDiagram
    autonumber
    actor U as Job Seeker
    participant RP as Resume Page (Client)
    participant HR as handleResume (Server Action)
    participant ET as extractText
    participant NLP as nlpExtraction
    participant LS as localStorage
    participant JP as Job Recommendation Page
    participant FJ as filterJobs (Server Action)
    participant DB as Prisma/PostgreSQL

    U->>RP: Upload .pdf/.docx or provide manual inputs
    alt file upload path
      RP->>HR: submit File
      HR->>ET: extractText(tempPath)
      ET->>NLP: nlpExtraction(rawText)
      NLP-->>ET: {Skills, Experience}
      ET-->>HR: parsed profile
      HR-->>RP: normalized resume profile
    else manual input path
      RP-->>RP: normalize form values
    end

    RP->>LS: save resumeData
    RP->>JP: navigate /job-recommendation
    JP->>LS: read resumeData
    JP->>FJ: filterJobs(skills, experience)
    FJ->>DB: query jobs + skills overlap
    DB-->>FJ: matching jobs
    FJ-->>JP: jobs[]
    JP-->>U: render match percentages + searchable list
```

### Purpose

- Shows exact runtime ordering for the main user value path.
- Makes branch behavior explicit (file upload path vs manual input path).
- Connects client behavior, server actions, and database query into one coherent timeline.

### Fruitfulness

- Excellent for debugging latency and failure points.
- Helps QA design end-to-end tests with clear checkpoints.
- Improves reliability because edge branches are visible, not assumed.

---

## 4) Component Diagram

### Diagram

```mermaid
flowchart TB
    subgraph Client[Next.js App Router - Client Layer]
      P1[app/page.tsx]
      P2[app/resume/page.tsx]
      P3[app/job-recommendation/page.tsx]
      P4[app/signup/page.tsx]
      UI[components/*]
      PR[app/Providers.tsx]
    end

    subgraph ServerActions[Server Actions Layer]
      A1[actions/handleResume.ts]
      A2[actions/extractText.ts]
      A3[actions/nlpExtraction.ts]
      A4[actions/filterJobs.ts]
      A5[actions/signup.ts]
    end

    subgraph Auth[Authentication Layer]
      AU1[app/lib/auth.ts]
      AU2[app/api/auth/[...nextauth]/route.ts]
    end

    subgraph Data[Data Layer]
      DB1[db/index.ts]
      DB2[prisma/schema.prisma]
      DB3[(PostgreSQL)]
    end

    subgraph Ingestion[Data Ingestion Pipeline]
      S1[scraping/scrapers/Hiringcafe.js]
      S2[scraping/run.js]
      S3[scraping/utils/savetoFile.js]
      S4[scraping/utils/saveToDb.js]
      D1[data/hiring-cafe-jobs.json]
    end

    P2 --> A1 --> A2 --> A3
    P3 --> A4
    P4 --> A5
    P4 --> AU1
    AU2 --> AU1
    ServerActions --> DB1
    DB1 --> DB2 --> DB3

    S1 --> S2 --> S3 --> D1
    D1 --> S4 --> DB3
```

### Purpose

- Presents system decomposition into deployable/logical modules.
- Clarifies dependency direction between UI, actions, auth, persistence, and offline ingestion scripts.

### Fruitfulness

- Useful for impact analysis before modifying a module.
- Encourages clean boundaries and reduces accidental tight coupling.
- Supports architecture reviews and maintainability planning.

---

## 5) Collaboration (Communication) Diagram

### Diagram (Recommendation Collaboration Network)

```mermaid
flowchart LR
    U[Job Seeker]
    RP[Resume Page]
    HR[handleResume]
    ET[extractText]
    NLP[nlpExtraction]
    LS[localStorage]
    JP[Job Recommendation Page]
    FJ[filterJobs]
    DB[(Prisma + PostgreSQL)]

    U -->|1: submit resume/manual data| RP
    RP -->|2: invoke upload processing| HR
    HR -->|3: delegate extraction| ET
    ET -->|4: parse profile| NLP
    NLP -->|5: return Skills/Experience| ET
    ET -->|6: return structured data| HR
    HR -->|7: send result| RP
    RP -->|8: persist candidate profile| LS
    RP -->|9: open recommendations page| JP
    JP -->|10: load profile| LS
    JP -->|11: request matching jobs| FJ
    FJ -->|12: query jobs and skills| DB
    DB -->|13: return candidate jobs| FJ
    FJ -->|14: return jobs list| JP
    JP -->|15: display ranked jobs| U
```

### Purpose

- Focuses on who collaborates with whom for a specific objective.
- Emphasizes responsibility hand-off between modules instead of pure timeline.

### Fruitfulness

- Great for identifying coordination bottlenecks and responsibility overload.
- Helps when refactoring service boundaries or extracting reusable modules.
- Useful in code reviews to validate that message flow aligns with intended ownership.

---

## Practical Usage Guidance

- Use the Class Diagram when updating Prisma models or matching structures.
- Use the Use Case Diagram when defining requirements or acceptance tests.
- Use the Sequence Diagram when debugging runtime behavior and failures.
- Use the Component Diagram when planning architecture changes.
- Use the Collaboration Diagram when reviewing responsibility distribution and refactor targets.

---

## Suggested Future Enhancements to This Wiki

1. Add separate sequence diagrams for login and scraping ingestion.
2. Add error/exception sequence overlays (invalid file type, empty skills, DB downtime).
3. Add deployment diagram for environments (local, staging, production).
4. Add security-focused misuse-case diagram (credential abuse, malformed uploads).
