# Database schema

The 2022 backend design for the AI Care app: 12 tables. It is redrawn here from the team's draw.io file, [design/database-schema.drawio](../design/database-schema.drawio). Open that file at [app.diagrams.net](https://app.diagrams.net) to see the original.

Field names and types are copied from the original, including its spelling (for example `eatting_time`). Some tables in the original list no primary key or no types. Where a type is missing, the diagram shows `string` as a placeholder. The relationships are read from the `*_id` fields.

```mermaid
erDiagram
    users ||--o{ house : owns
    users ||--o{ emergency_contact : has
    users ||--o{ post : writes
    users ||--o{ comment : writes
    users ||--o{ reaction : gives
    users ||--o{ upload : uploads
    house ||--o{ room : contains
    house ||--o{ elder : "is home of"
    room ||--o{ camera : contains
    camera ||--o{ event : records
    elder ||--o{ behaviour : "is summarized in"
    post ||--o{ comment : has
    post ||--o{ reaction : has

    users {
        varchar id PK
        varchar username
        varchar password
        varchar full_name
        varchar address
        bit gender
        bit active
        datetime dob
        varchar phone
        varchar email
        datetime created_at
    }
    house {
        varchar id PK
        varchar name
        text address
        text note
        varchar user_id FK
        datetime created_at
        datetime updated_at
    }
    room {
        varchar name
        float area
        varchar house_id FK
        text note
        datetime created_at
        datetime updated_at
    }
    camera {
        varchar id PK
        varchar name
        text stream_URL
        varchar password
        text note
        varchar room_id FK
        datetime created_at
        datetime updated_at
    }
    elder {
        varchar id PK
        bigint ai_id "track ID from the AI pipeline"
        varchar name
        varchar house_id FK
        datetime created_at
        datetime updated_at
    }
    emergency_contact {
        varchar id PK
        varchar name
        varchar phone
        varchar user_id FK
        datetime created_at
        datetime updated_at
    }
    event {
        string name
        string camera_id FK
        varchar status
        datetime time
        text description
        varchar event_image
        datetime created_at
        datetime updated_at
    }
    behaviour {
        int eatting_time
        int sleeping_time
        int liedown_time
        varchar elder_id FK
        datetime start_time
        datetime end_time
    }
    post {
        string user_id FK
        string title
        string content
        string visible
        string made_visible_by "admin_id"
    }
    comment {
        string user_id FK
        string post_id FK
        string content
    }
    reaction {
        string user_id FK
        string post_id FK
        string type
    }
    upload {
        string user_id FK
        string url
    }
```

## How the tables map to the app

- `users`, `house`, `room`, `camera`: the account and the camera setup (scenarios 1 and 3 in the [functional spec](functional-spec.md)).
- `elder`: a monitored person. `ai_id` links the person to the tracking ID that the vision pipeline assigns.
- `event`: an alert raised by the vision pipeline, with a snapshot image (scenario 2).
- `behaviour`: time spent eating, sleeping and lying down per period, for the behavior reports in the pitch.
- `emergency_contact`: scenario 5.
- `post`, `comment`, `reaction`, `upload`: the Handbook blog (scenario 4). Posts need admin approval (`made_visible_by`).

Reminders (scenario 6) have no table in this draft.
