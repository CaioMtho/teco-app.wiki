
```mermaid
erDiagram

PROFILES {
  uuid id PK
  text full_name
  text avatar_url
  user_defined type
  text cpf_cnpj
  boolean is_verified
  user_defined location
  timestamptz created_at
  timestamptz updated_at
  timestamptz deleted_at
}

REQUESTS {
  uuid id PK
  uuid requester_id FK
  text title
  text description
  numeric budget_range
  user_defined status
  user_defined location
  boolean is_remote
  timestamptz created_at
  timestamptz updated_at
}

PROPOSALS {
  uuid id PK
  uuid request_id FK
  uuid provider_id FK
  numeric amount
  text message
  user_defined status
  timestamptz created_at
  timestamptz updated_at
  timestamptz deleted_at
}

TRANSACTIONS {
  uuid id PK
  uuid proposal_id FK
  numeric amount
  user_defined status
  timestamptz created_at
  timestamptz updated_at
}

CHATS {
  uuid id PK
  uuid request_id FK
  uuid requester_id FK
  uuid provider_id FK
  timestamptz created_at
  timestamptz deleted_at
}

MESSAGES {
  uuid id PK
  uuid chat_id FK
  uuid sender_id FK
  text content
  timestamptz created_at
  timestamptz updated_at
  timestamptz deleted_at
}

REVIEWS {
  uuid id PK
  uuid request_id FK
  uuid reviewer_id FK
  uuid reviewee_id FK
  int rating
  timestamptz created_at
  timestamptz updated_at
}

SKILLS {
  uuid id PK
  text name
}

PROFILE_SKILLS {
  uuid profile_id FK
  uuid skill_id FK
}

REQUEST_SKILLS {
  uuid request_id FK
  uuid skill_id FK
}

PROFILES ||--o{ REQUESTS : requester
PROFILES ||--o{ PROPOSALS : provider
PROFILES ||--o{ CHATS : requester
PROFILES ||--o{ CHATS : provider
PROFILES ||--o{ MESSAGES : sender
PROFILES ||--o{ REVIEWS : reviewer
PROFILES ||--o{ REVIEWS : reviewee

REQUESTS ||--o{ PROPOSALS : receives
REQUESTS ||--o{ CHATS : has
REQUESTS ||--o{ REVIEWS : context
REQUESTS ||--o{ REQUEST_SKILLS : requires

PROPOSALS ||--|| TRANSACTIONS : generates

CHATS ||--o{ MESSAGES : contains

SKILLS ||--o{ PROFILE_SKILLS : ""
SKILLS ||--o{ REQUEST_SKILLS : ""

PROFILES ||--o{ PROFILE_SKILLS : has

```