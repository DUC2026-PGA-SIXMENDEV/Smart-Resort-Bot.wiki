```text
+----------------------+
|        USERS         |
+----------------------+
| PK user_id           |
| username             |
| first_name           |
| last_name            |
| email                |
| phone                |
| created_at           |
+----------------------+
          |
          | 1 : M
          |
          v
+----------------------+
|      BOOKINGS        |
+----------------------+
| PK booking_id        |
| FK user_id           |
| FK room_id           |
| check_in             |
| check_out            |
| booking_date         |
+----------------------+
          ^
          |
          | M : 1
          |
+----------------------+
|        ROOMS         |
+----------------------+
| PK room_id           |
| room_type            |
| price                |
| status               |
+----------------------+

+----------------------+
| ADMIN_NOTIFICATIONS  |
+----------------------+
| PK notification_id   |
| FK user_id           |
| message              |
| is_read              |
| created_at           |
+----------------------+
          ^
          |
          | M : 1
          |
+----------------------+
|        USERS         |
+----------------------+

Relationships
-------------
USERS (1) ------ (M) BOOKINGS
ROOMS (1) ------ (M) BOOKINGS
USERS (1) ------ (M) ADMIN_NOTIFICATIONS
```