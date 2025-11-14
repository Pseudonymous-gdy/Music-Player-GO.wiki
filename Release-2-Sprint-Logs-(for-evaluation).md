## User Stories

### 1. What we've encountered?
In the app, the logic of playing songs are:
- 1. We need to manually enqueue for each songs and the player would play them only by sequence.
- 2. We could enter an album and play songs in sequence limited to that album.
- 3. We could shuffle the order of playing **all** the music, while the player play them by the shuffled sequence.
Such playing mechanism is overly inflexible which might impair users' experience.

### 2. What do we expect?
We hope to implement:
- 1. Random play by sequence to enable more flexible experience.
- 2. An automatic play by user preference (based on users' behavior)

## Non-Functional Requirements for Release 2

### NFR-1: User Interaction Data Logging & Reward Traceability

* The system **shall continuously log** all relevant user interaction events (e.g., play, pause, skip, like) with **timestamped, loss-free, and ordered records** to support reliable reward definition in the reinforcement learning module.
* The logging mechanism **shall not introduce noticeable latency** in UI response (e.g., additional UI latency < 100 ms per interaction on mid-range Android devices).
* Logged data **shall be persisted and recoverable** across app restarts and transient network failures.
* User interaction data collection **shall comply with privacy and consent requirements**, allowing users to opt in/out where required by policy.

### NFR-2: Python–Kotlin Interface (Interoperability, Reliability, Performance)

* The Android (Kotlin) client and Python recommendation service **shall communicate through a well-defined, versioned API contract**, such that backward-compatible changes do not break existing clients.
* Request/response formats **shall be strictly validated** on both sides; invalid payloads must be rejected with clear error codes and logged for diagnostics.
* Under normal network conditions (e.g., 4G/Wi-Fi), **end-to-end recommendation latency** (request → response received on device) **shall remain within an acceptable bound** (e.g., p95 < 500 ms).
* The interface **shall handle network failures gracefully**, including timeouts and retries with exponential backoff, without crashing the app or blocking the UI thread.
* All communication **shall be secure** (e.g., via HTTPS or equivalent), ensuring data confidentiality and integrity in transit.

### NFR-3: Music Encoder (Performance, Consistency, Extensibility)

* The music encoding module **shall produce fixed-dimensional feature vectors with a stable schema**, such that downstream models can rely on consistent input size and ordering across releases.
* Encoding **shall be deterministic**: the same audio input under the same configuration shall always yield identical feature vectors.
* The encoder **shall process a typical track within a predefined time budget** (e.g., < X seconds on the target server/processing environment) to avoid bottlenecking the training or recommendation pipeline.
* The encoder architecture **shall be modular and extensible**, allowing future replacement or augmentation (e.g., with deep audio models) without breaking existing API contracts to the recommender.

### NFR-4: LinUCB-based Recommender (Robustness, Configurability, Observability)

* The LinUCB implementation **shall consume user behavior logs and feature vectors via stable, typed interfaces**, ensuring compatibility with current and future data schemas.
* Hyperparameters for LinUCB (e.g., exploration coefficient, regularization) **shall be configurable at runtime or via configuration files**, without code changes or redeployment of the mobile app.
* The recommender **shall expose metrics and logs** (e.g., selection counts per arm, reward statistics, confidence bounds) to support monitoring, debugging, and future offline evaluation.
* The design **shall allow integration of additional deep learning components** (e.g., neural encoders or LSTM-based preference models) without violating existing API contracts or degrading baseline LinUCB performance guarantees.
* In case of model or service failure, the system **shall fall back to a safe default strategy** (e.g., popularity-based or random recommendations), ensuring the app remains functional.


## Workflow & Design (Use case modelling)
Our system follows a layered client–server architecture. At the presentation layer, the mobile UI (implemented in Kotlin) lets the user select or upload a playlist and then sends the playlist metadata and song identifiers to a Python-based recommendation API. In the service layer, this API orchestrates two core backend components: a music encoding module and a reinforcement learning (RL) recommender. The music encoder transforms raw song metadata and audio-derived attributes into fixed-length feature vectors and persists them in a feature store. The RL layer, implemented as a LinUCB-based recommender optionally augmented with an RNN user-preference model (not yet fully implemented) consumes these feature vectors and the current parameter store to select the next song to play. The API returns the recommended song information back to the UI, which starts playback and records user behaviors such as play, skip, and like. These interaction logs are aggregated into scalar rewards and uploaded to the backend, where the RL component updates its LinUCB matrices and RNN state and writes updated parameters back to storage. This feedback loop cleanly separates concerns across UI, service orchestration, and ML/data layers while enabling continual online learning.

```mermaid
graph TD
    subgraph UI_Layer
        UI["Mobile App UI (Kotlin)"]
    end

    subgraph Service_Layer
        API["Recommendation API (Python)"]
    end

    subgraph ML_and_Data_Layer
        ENCODER["SongFeatureEncoder (Music Encoder)"]
        RL["Recommender (LinUCB + RNN)"]
        STORE["(Feature and Parameter Store)"]
    end

    %% Request flow
    UI -->|Upload playlist metadata| API
    API -->|Prepare or lookup features| ENCODER
    ENCODER -->|Persist song feature vectors| STORE
    ENCODER -->|Return feature vectors| API
    API -->|Request recommendation with feature vectors| RL
    RL -->|Load or save A, b, RNN state| STORE
    RL -->|Top-N recommended songs| API
    API -->|Recommended song info| UI

    %% Feedback loop
    UI -->|Reward based on user interactions: play / skip / like| API
    API -->|"Feedback (x_t,a, reward)"| RL
    RL -->|Update parameters| STORE
```
```mermaid
sequenceDiagram
    actor User as User
    participant UI as Mobile App (Kotlin)
    participant API as Recommendation API (Python)
    participant ENC as SongFeatureEncoder
    participant RL as Recommender (LinUCB + RNN)
    participant STORE as Feature/Param Store

    %% 用户触发播放
    User ->> UI: Select playlist / press "Play"

    %% 上传播放列表与歌曲信息
    UI ->> API: POST /playlist (playlist metadata, song IDs)

    %% 后端准备特征
    API ->> STORE: Query existing song feature vectors
    alt Some features missing
        API ->> ENC: encode(songs)
        ENC ->> STORE: save(feature vectors)
    end
    API ->> STORE: Load feature vectors for playlist

    %% 调用强化学习推荐
    API ->> RL: recommend(feature vectors, user context)
    RL ->> STORE: Load LinUCB A,b and RNN state
    RL -->> API: Top-N recommended song IDs

    %% 返回推荐结果并播放
    API -->> UI: Recommended songs (metadata)
    UI ->> User: Display & play recommended song

    %% 收集用户行为并反馈为奖励
    loop While user is listening
        User ->> UI: Play / skip / like / etc.
        UI ->> API: Log user interaction
        UI ->> UI: Compute reward from interaction
        API ->> RL: feedback(x_t,a, reward)
        RL ->> STORE: Update A,b and RNN state
    end
```

```mermaid
classDiagram
    class MusicItem {
        +id
        +features
        +name
        +artist
        +MusicItem(id, features=None, name=None, artist=None, **kwargs)
        +load_x(storage, id_col="ID")
    }

    class Recommender {
        +storage
        +playlist
        +alpha
        +l2
        +policy
        +discount
        +_A
        +_b
        +last_selected_id
        +Recommender(storage, playlist=None, alpha=1.0, l2=1.0, initialization=True, policy="LinUCB", discount=0.7, **kwargs)
        +load_params()
        +save_params()
        +selection(n)
        +add_item(item)
        +remove_item(item)
        +feedback(item, reward)
    }

    class RNN {
        +dim
        +hidden_size
        +storage
        +nonlinearity
        +X_t_1
        +h_t_1
        +beta_t
        +RNN(dim, storage, hidden_size, nonlinearity="tanh")
        +forward(feature, h0=None)
        +save_model()
        +load_model()
        +train_per_update(features, reward, lr=1e-3)
    }

    Recommender "1" o--> "*" MusicItem : manages
    Recommender "1" *-- "0..1" RNN : uses (LinUCB+)
```
```mermaid
classDiagram
    class SongFeatureEncoder {
        +categorical_cols
        +tag_cols
        +numeric_cols
        +index_map
        +numeric_stats
        +numeric_order
        +numeric_offset
        +dimension
        +SongFeatureEncoder(categorical_cols=None, tag_cols=None, numeric_cols=None)
        +fit(df)
        +transform(df)
        +transform_row(row)
        +_split_tags(raw_value, pattern=None)
    }
```

