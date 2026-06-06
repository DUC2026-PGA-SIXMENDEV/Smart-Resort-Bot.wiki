 Physical Entity‐Relationship


```mermaid
erDiagram

    USERS ||--o{ BOOKINGS : makes
    ROOMS ||--o{ BOOKINGS : contains
    USERS ||--o{ ADMIN_NOTIFICATIONS : receives

    USERS {
        int user_id PK
        string username
        string first_name
        string last_name
        string email
        string phone
        datetime created_at
    }

    BOOKINGS {
        int booking_id PK
        int user_id FK
        int room_id FK
        date check_in
        date check_out
        datetime booking_date
    }

    ROOMS {
        int room_id PK
        string room_type
        decimal price
        string status
    }

    ADMIN_NOTIFICATIONS {
        int notification_id PK
        int user_id FK
        string message
        boolean is_read
        datetime created_at
    }
```
erDiagram

erDiagram

    USERS ||--o{ BOOKINGS : makes
    ROOMS ||--o{ BOOKINGS : contains
    USERS ||--o{ ADMIN_NOTIFICATIONS : receives

    USERS {
        int user_id PK
        string username
        string first_name
        string last_name
        string email
        string phone
        datetime created_at
    }

    BOOKINGS {
        int booking_id PK
        int user_id FK
        int room_id FK
        date check_in
        date check_out
        datetime booking_date
    }

    ROOMS {
        int room_id PK
        string room_type
        decimal price
        string status
    }

    ADMIN_NOTIFICATIONS {
        int notification_id PK
        int user_id FK
        string message
        boolean is_read
        datetime created_at
    }



