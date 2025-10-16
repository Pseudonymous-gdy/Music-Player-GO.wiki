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