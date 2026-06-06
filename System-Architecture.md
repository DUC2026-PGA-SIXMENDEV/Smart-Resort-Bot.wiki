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


## 📁 Project Structure

```
Smart-Resort-Bot/
├── main.py                    # 🚀 Entry point — run this
├── config.py                  # ⚙️  Environment & config loader
├── .env                       # 🔑 Your secret keys (edit this!)
├── requirements.txt           # 📦 Python dependencies
├── bot.log                    # 📋 Runtime log (auto-created)
│
├── data/
│   └── resort_data.json       # 🏨 All resort info (customize this!)
│
└── src/
    ├── __init__.py            # 📦 Package initializer
    ├── handlers/
    │   ├── start_handler.py   # 👋 /start & /help commands
    │   ├── customer_handler.py# 💬 menu navigation
    │   ├── booking_handler.py # 📋 6-step booking flow
    │   └── admin_handler.py   # 👨‍💼 Staff admin panel
    ├── services/
    │   ├── database.py        # 💾 SQLite async database
    │   ├── sheets_service.py  # 📊 Google Sheets API service
    │   └── gspread_workflow.py# 🔄 Google Sheets workflow manager
    ├── keyboards/
    │   ├── menus.py           # ⌨️  All Telegram inline keyboards
    │   └── calendar.py        # 📅 Inline Calendar component
    └── model/
        └── schema.sql         # 🗃️ Database schema SQL
```

---

## 🏨 Customizing Your Resort

Edit **`data/resort_data.json`** to update:
- Resort name, description, location, contact
- Room types, prices, amenities
- Facilities and operating hours
- Special packages and deals
- Policies (check-in, cancellation, etc.)

---

## 👨‍💼 Admin Commands (Staff Only)

| Command | Description |
|---|---|
| `/admin` | Open admin control panel |
| `/stats` | View detailed statistics |
| `/broadcast <message>` | Send message to ALL users |

**To become admin:** Add your Telegram User ID to `ADMIN_IDS` in `.env`

---

## 📋 Customer Commands

| Command | Description |
|---|---|
| `/start` | Open main menu |
| `/help` | Show help & tips |
| `/cancel` | Cancel current booking |

---

## 🔄 Bot Flow

```
Customer → /start
    → Main Menu
        ├── 🛏️ Rooms → Select room → See details → Book
        ├── 🏊 Facilities → View all facilities
        ├── 📋 Book Room → 6-step booking form
        │       ├── Step 1: Guest name
        │       ├── Step 2: Check-in date
        │       ├── Step 3: Check-out date
        │       ├── Step 4: Room type
        │       ├── Step 5: Number of guests
        │       ├── Step 6: Special requests
        │       └── → Confirm → Admin notified
        ├── 📦 Packages → View deals
        ├── 📜 Policies → View rules
        ├── 📍 Location → Map link
        ├── 📞 Contact → WhatsApp / Facebook
        └── ⭐ My Bookings → View history & rate

Admin ← 🔔 New booking notification
    → ✅ Confirm or ❌ Decline
    → Customer auto-notified
```

---

## 🛠️ Requirements

- Python 3.10+
- Telegram Bot Token 

---

## Render Deployment

This bot now supports Render Web Services.

Recommended Render settings:

```text
Build Command: pip install -r requirements.txt
Start Command: python main.py
```

Required environment variables on Render:

```text
TELEGRAM_BOT_TOKEN=your BotFather token
ADMIN_IDS=your Telegram user id, or comma-separated ids
GOOGLE_SHEETS_NAME=Resort Bookings
GOOGLE_SHEETS_CREDS_JSON=paste the full Google service-account JSON here
AVAILABILITY_REFRESH_SECONDS=60
WEBHOOK_URL=https://your-render-service-name.onrender.com
WEBHOOK_PATH=telegram
DROP_PENDING_UPDATES=false
```

Do not commit `.env` or `credentials.json`. They are intentionally ignored by git.

If you do not know the Render URL yet, deploy once, copy the generated `https://...onrender.com` URL, set `WEBHOOK_URL`, then redeploy.




