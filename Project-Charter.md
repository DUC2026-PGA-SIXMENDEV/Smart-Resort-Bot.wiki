# Project Charter: Smart Resort Bot

## 1. Problem Statement
The Smart Resort currently manages room bookings manually through phone calls and messages. This manual process leads to:
* **Missed inquiries** and slow response times.
* **Double bookings**, especially during late hours.
* **Inefficiency** for staff and customers.

**Solution:** A Telegram bot provides a faster, simpler, and more accessible interface for customers compared to a full website or mobile app, leveraging a platform they already use.

---

## 2. Project Objectives (SMART)

*   **Specific:** The bot will enable customers to view room info, check availability, make bookings, and receive automated FAQ responses.
*   **Measurable:** 
    *   Support at least **10 concurrent users**.
    *   Successful **Firebase** data persistence.
    *   Response time under **3 seconds**.
*   **Achievable:** Development is feasible within **7 weeks** using Node.js, Firebase, and the Telegram Bot API.
*   **Relevant:** Directly solves booking management issues by automating customer interactions.
*   **Time-bound:** The system will be fully completed and tested by **Week 12**.

---

## 3. Scope Boundaries

### ✅ In-Scope (Functional Features)
*   User room booking system.
*   Real-time availability checking.
*   FAQ auto-response system.
*   Booking confirmation notifications.
*   Admin dashboard/management.

### ❌ Out-of-Scope (Future Phases)
*   Online credit card payment processing.
*   Multi-language support.
*   Native mobile application development.
*   AI-driven recommendation engine.

---

## 4. Technical Constraints

| Category | Requirement |
| :--- | :--- |
| **Budget** | Under $5,000 |
| **Platform** | Telegram Bot API |
| **Backend** | Node.js |
| **Database** | Firebase (Real-time/Firestore) |
| **Hosting** | Low-cost cloud hosting |
| **Data Integrity** | Persistent session and booking storage |