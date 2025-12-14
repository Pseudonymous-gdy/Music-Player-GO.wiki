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

## Release 3 Architecture

```mermaid
sequenceDiagram
    %% Participants
    participant App as "Mobile App (Kotlin)"
    participant API as "Recommendation API (Python)"
    participant Enc as "SongFeatureEncoder"
    participant Rec as "Recommender (LinUCB / LinUCB+RNN)"
    participant Store as "Feature / Parameter Store"
    participant FB as "Firebase (Analytics)"
    participant Ingest as "Behavior Ingestion & Aggregation"

    %% Initial request
    App->>API: Select playlist / press "Play"\n(playlist metadata, song IDs)

    %% Prepare song features
    API->>Enc: encodeOrLookup(song IDs)
    Enc->>Store: Query existing song feature vectors
    Store-->>Enc: Existing feature vectors
    Enc-->>API: Feature vectors for playlist\n(missing ones encoded if needed)

    %% Recommendation call
    API->>Rec: recommend(features, user config)\n(LinUCB or LinUCB+RNN)
    Rec->>Store: Load A, b, RNN parameters
    Store-->>Rec: Current A, b, RNN weights
    Rec-->>API: Top-N recommended songs
    API-->>App: Recommended song info
    App->>App: Display UI & start playback

    %% Online interaction & feedback loop
    loop While user is listening
        App-->>API: Low-latency events:\nplay / skip / favorite,\nlistening time
        App-->>FB: Analytics event (optional)
        FB-->>Ingest: Mirrored event\n(delayed cloud log)
        API->>Ingest: Forward local event
        Ingest->>Rec: Compute scalar reward r_t\nand call feedback(item, r_t)
        Rec->>Store: Update A, b, RNN\n(write back to parameter store)
    end
```

```mermaid
classDiagram

  class MusicItem {
    +id: int|string
    +features: np.ndarray
    +name: str
    +artist: str
    +MusicItem(id, features, name, artist)
    +load_x(storage, id_col)
  }

  class Recommender {
    -storage: str
    -playlist: list~MusicItem~
    -alpha: float
    -l2: float
    -policy: str  %% "LinUCB" or "LinUCB+"
    -discount: float
    -_A: dict
    -_b: dict
    -rnn_model: RNN
    -last_selected_id
    +Recommender(storage, playlist, alpha, l2, initialization, policy, discount, **kwargs)
    +load_params()
    +save_params()
    +selection(n): list~MusicItem~
    +add_item(item)
    +remove_item(item)
    +feedback(item, reward)
  }

  class RNN {
    +dim: int
    +hidden_size: int
    +storage: str
    +nonlinearity: str
    -W_ih
    -b_ih
    -W_hh
    -b_hh
    -W_output
    -b_output
    -X_t_1
    -h_t_1
    -beta_t
    +forward(feature, h0)
    +save_model()
    +load_model()
    +load_model_from_pretrained(path)
    +train_per_update(features, reward, lr)
  }

  class UserSimulator {
    +dim: int
    +global_drift_std: float
    +temp_decay: float
    +merge_lambda: float
    +noise_std: float
    +reward_mode: str
    +logistic_temp: float
    -rng
    -t: int
    -global_pref: np.ndarray
    -temp_pref: np.ndarray
    +reset(resample_global)
    +get_realtime_pref(): np.ndarray
    +step(item_or_feature, return_info)
  }

  class SongFeatureEncoder {
    +categorical_cols
    +tag_cols
    +numeric_cols
    +index_map
    +numeric_stats
    +numeric_order
    +numeric_offset
    +dimension: int
    +SongFeatureEncoder(categorical_cols, tag_cols, numeric_cols)
    +fit(df)
    +transform(df)
    +transform_row(row)
  }

  %% Relationships
  Recommender "1" o-- "*" MusicItem : manages
  Recommender "1" o-- "0..1" RNN : uses\n(LinUCB+)
  SongFeatureEncoder ..> MusicItem : encodes\nfeatures
  UserSimulator ..> MusicItem : consumes\nfeatures
```

```mermaid
graph TD
  %% ---------- UI & Cloud ----------
  subgraph UI_Layer["UI Layer"]
    App["Mobile App / Kotlin"]
  end

  subgraph Cloud_Services["Cloud Services"]
    Firebase["Firebase (Analytics / Events)"]
  end

  %% ---------- Service Layer ----------
  subgraph Service_Layer["Service Layer (Python API)"]
    RecAPI["Recommendation API"]
    Ingest["Behavior Ingestion & Aggregation"]
  end

  %% ---------- ML & Data Layer ----------
  subgraph ML_Data_Layer["ML & Data Layer"]
    SongFeatEnc["SongFeatureEncoder (metadata)"]
    SongEncReal["SongEncoder (librosa + FMA, offline)"]
    FeatureStore["Song Feature Store (CSV / NPZ)"]
    ParamStore["Feature & Parameter Store (A, b, RNN)"]
    RecCore["Recommender (LinUCB / LinUCB+RNN)"]
    Trainer["TrainAdvancebyRealEncoder.py (offline trainer)"]
    UserSimPool["UserSimulator Pool"]
  end

  %% ---------- Online recommendation flow ----------
  App -->|"select / upload playlist,\nsong IDs"| RecAPI
  App -->|"request recommendation"| RecAPI

  RecAPI -->|"prepare / lookup\nsong features"| SongFeatEnc
  SongFeatEnc --> FeatureStore
  FeatureStore -->|"feature vectors\nfor playlist"| RecAPI

  RecAPI -->|"features + user config\n(LinUCB vs LinUCB+)"| RecCore
  RecCore -->|"load / save\nA, b, RNN"| ParamStore
  RecCore -->|"top-N songs"| RecAPI
  RecAPI -->|"recommended song info"| App

  %% ---------- Behavior logging (local + Firebase) ----------
  App -->|"low-latency events:\nplay / skip / favorite,\nlistening time"| Ingest
  Firebase -->|"analytics events\n(delayed)"| Ingest
  Ingest -->|"scalar rewards\n(O, L, Δt → r)"| RecCore

  %% ---------- Offline pretraining with real embeddings ----------
  SongEncReal -->|"persist song\nembeddings"| FeatureStore
  FeatureStore -->|"song embeddings"| Trainer
  Trainer -->|"simulated interactions\n(reward, β_t)"| UserSimPool
  Trainer -->|"pretrain LinUCB+RNN\non real embeddings"| RecCore
  Trainer -->|"save pretrained\nA, b, RNN"| ParamStore
```