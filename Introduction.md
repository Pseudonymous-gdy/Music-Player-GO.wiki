## Plan and Architecture for Implementing

We hope to create a smart playing system that helps users **(i)** smooth and refine their listening experience, and **(ii)** help them explore music of different genres to refresh their experience.
To implement this, we imagine a workflow of corporate *Reinforcement Learning* for a local "recommendation" system. Architecture is given below.

```mermaid
flowchart LR
A["User Interface"] --> B["Reward (User behavior)"]
B -.- C["Database"]
A --> C
C --> A
C --> D["Music Encoding"]
D --> C
C --> E["Policy"]
E --> C
E --> A
B -.- E

classDef Kotlin fill:#acf,stroke:#333,stroke-width:1.5px;
classDef Python  fill:#f5d5c5,stroke:#999,stroke-width:1.5px;

class A,B,C Kotlin
class D,E Python
```

```mermaid
sequenceDiagram
  autonumber
  participant UI as Android UI
  participant GW as API Gateway
  participant RL as RL Service
  participant FS as Feature API
  participant ST as State Store
  participant DB as Events DB

  UI->>GW: POST /v1/bandit/decide (candidates, context)
  GW->>RL: decide()
  RL->>ST: load A_inv, b, theta, priors
  RL->>FS: fetch embeddings and meta
  RL->>RL: build x with LSTM state
  RL->>RL: score = theta^T x + alpha * sqrt(x^T A_inv x)
  RL-->>GW: decision_id, chosen song, propensity
  GW-->>UI: chosen song

  UI->>GW: POST /v1/bandit/feedback (decision_id, events)
  GW->>RL: feedback(...)
  RL->>RL: r = reward shaping
  RL->>ST: Sherman-Morrison update
  RL->>DB: append events and propensity

  note over GW,UI: If timeout, client uses local smart shuffle
```

```mermaid
flowchart TB
  %% --- Lanes ---
  subgraph Client_Android_Kotlin_UI
    C1[Mobile App / Player UI]
    C2["Smart Shuffle Controller (fallback)"]
    C3[Event Logger - Room/SQLite]
    C4[Batch Uploader - WorkManager]
  end

  subgraph API_Gateway_Kotlin
    G1[Gateway - Auth / AB / RateLimit]
    G2[Decision API]
    G3[Feedback API]
  end

  subgraph RL_Service_Python
    R1[Hybrid Policy - LinUCB + LSTM]
    R2[Diversity and Constraints]
    R3[Reward Shaping]
    R4[State Client - A_inv, b, theta]
  end

  subgraph Encoding_Python_API
    F1[Feature API - embeddings and meta]
    F2[(FAISS Index)]
    F3[(Embedding Store)]
  end

  subgraph Data_Platform
    D1[(Events DB)]
    D2[(Redis Cache - A_inv, b, theta)]
    D3[(Snapshots - Models and Priors)]
    D4[Airflow - Training and Jobs]
    D5[Dashboards - Grafana and Metabase]
  end

  %% --- Main decision path ---
  C1 -- Request next track (candidates + context) --> G2
  G2 --> G1
  G1 --> R1
  R1 -->|fetch features| F1
  F1 --> F2
  F1 --> F3
  R1 -->|rank and explore| R2
  R1 --> R4
  R4 --> D2
  R1 -- decision (decision_id, song, propensity) --> G1
  G1 --> G2
  G2 -- chosen track --> C1

  %% --- Timeout fallback on client ---
  G2 -. timeout (eg 150ms) .-> C2
  C2 -. local smart shuffle .-> C1

  %% --- Playback and feedback loop ---
  C3 --> C4
  C4 -- batch upload --> G3
  G3 --> G1
  G1 --> R3
  R3 --> R1
  R1 -->|Sherman-Morrison update| D2
  G1 --> D1

  %% --- Model and feature updates / observability ---
  D4 --> F3
  D4 --> R1
  D4 --> D3
  D3 --> R4
  D1 --> D5
  D2 --> D5
```