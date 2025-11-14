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

## Non-Functional Requirements

## Workflow & Design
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

