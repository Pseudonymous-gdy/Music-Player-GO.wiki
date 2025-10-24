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
%% 2) Decision & Feedback Sequence (Server-side Policy with timeout fallback)
sequenceDiagram
  autonumber
  participant UI as Android UI (Kotlin)
  participant GW as API Gateway (Kotlin)
  participant RL as RL Service (Hybrid LinUCB + LSTM)
  participant FS as Feature API / Store (Python)
  participant ST as State Store (A_inv, b, θ)
  participant DB as Events DB

  UI->>GW: POST /v1/bandit/decide {candidates, context}
  GW->>RL: decide()
  RL->>ST: load (A_inv, b, priors, α, λ)
  RL->>FS: fetch embeddings / context features
  RL->>RL: LSTM(h_{t-1}, seq_ctx) → h_t
  RL->>RL: x = concat(embedding, meta, h_t, context)
  RL->>RL: score = θᵀ x + α·sqrt(xᵀ A_inv x)
  RL->>RL: Top-p/TS sampling + diversity/artist throttle
  RL-->>GW: {decision_id, chosen, propensity, policy_version}
  GW-->>UI: chosen song

  par Playback & Feedback
    UI->>GW: POST /v1/bandit/feedback {decision_id, events}
    GW->>RL: feedback(decision_id, events)
    RL->>RL: r = reward_shaping(events)
    RL->>ST: Sherman–Morrison update(A_inv, b, x, r)
    RL->>DB: append events + propensity
  and Timeout fallback
    GW-->>UI: fallback (local smart shuffle)
  end
```

