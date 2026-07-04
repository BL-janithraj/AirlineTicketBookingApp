# ✈️ Airline Ticket Booking Application — Enterprise Java System

![Java Version](https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Clean%20OOP%20%7C%20GoF%20Patterns-007396?style=for-the-badge)
![Data Structures](https://img.shields.io/badge/DSA-Graph%20%7C%20LRU%20%7C%20PriorityQueue-0052CC?style=for-the-badge)
![Git Workflow](https://img.shields.io/badge/Git-Feature--Branch%20Workflow-F05032?style=for-the-badge&logo=git&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A robust, enterprise-grade **Airline Ticket Booking Application** engineered in Java 17+. This system orchestrates core civil aviation workflows including role-based user authentication, interactive cabin seat mapping, automated fare calculations, reactive notification systems, Air Traffic Control (ATC) API integrations, and highly-optimized route indexing.

Built adhering strictly to **SOLID design principles** and standard **Gang of Four (GoF) design patterns**. It features custom data structures and algorithms (DSA) optimized for high throughput, utilizing modern Java capabilities such as Records, Text Blocks, Pattern Matching, and the Streams API.

---

## 🏗️ Architecture & Design Patterns

| Pattern | Module | Description |
|:---|:---|:---|
| **State Pattern** | Booking (UC04) | Controls booking lifecycle: `INITIATED` → `SEAT_SELECTED` → `PAYMENT_PENDING` → `CONFIRMED`/`CANCELLED` |
| **Strategy Pattern** | Payment (UC05), Notification (UC12), Reports (UC13) | Interchangeable payment gateways (UPI, Card, EMI), notification channels, and report exporters |
| **Observer Pattern** | Notification (UC12) | Passenger subscriptions for live flight events and real-time delay/boarding alerts |
| **Rule Engine Pattern** | Business Rules (UC16) | Sequential pricing pipeline: Advance Discounts → Festive Surge → Excess Baggage → Tiered GST |
| **Adapter Pattern** | Integration (UC18) | Bridges internal domain calls to external REST payloads with retry logic and ATC telemetry |
| **Singleton Pattern** | System Managers (UC11) | Double-Checked Locking (DB Pool), Bill Pugh (Config), Enum Singleton (Cache) |
| **PriorityQueue (DSA)** | Priority Booking (UC10) | EXPRESS/REGULAR tier sorting with FIFO tie-breaking and aging to prevent starvation |
| **Graph Adjacency List (DSA)** | Search Optimization (UC15) | Airport hub graph enabling O(K) 1-stop connecting route discovery |
| **LRU Cache + TTL (DSA)** | Search Optimization (UC15) | LinkedHashMap + ConcurrentHashMap with access-order eviction and TTL expiration |
| **Java Stream API** | Flight Search (UC02), Analytics (UC13) | Multi-criteria filtering with groupingBy, minBy, summingInt, averagingDouble |

---

## 📦 Module Breakdown (18 Use Cases)

| # | Module | Key Features |
|:---|:---|:---|
| UC01 | User Management | SHA-256 auth, OTP, session tokens, RBAC (Passenger, Admin, AirlineStaff) |
| UC02 | Flight Search & Discovery | Multi-filter search, stream aggregations by airline/price/time slot |
| UC03 | Seat Selection | ASCII seat map, Emergency Exit eligibility validation, group auto-assign |
| UC04 | Booking Management | State machine, PNR generation, 15-min seat hold, PDF e-ticket |
| UC05 | Payment Processing | UPI/Card/EMI strategies, idempotency checks, promo codes, refund engine |
| UC06 | Booking Modification | Fare difference calculation, anti-fraud name correction |
| UC07 | Booking Cancellation | Time-based penalty tiers, partial group cancellation, refund recalculation |
| UC08 | Flight Management | Dynamic surge pricing, live status updates (ON_TIME, DELAYED, CANCELLED) |
| UC09 | Airport Management | Terminal/gate/facility tracking, capacity management |
| UC10 | Priority Booking Queue | PriorityQueue with aging algorithm to prevent queue starvation |
| UC11 | Singleton Managers | DB connection pool, system config, memory cache — all thread-safe |
| UC12 | Notification System | Observer-based flight event pub/sub, multi-channel dispatch (Email/SMS/WhatsApp) |
| UC13 | Reporting & Analytics | PDF/CSV exporters (Strategy Pattern), occupancy and revenue metrics |
| UC14 | Online Check-In | Passenger check-in records, boarding pass generation, baggage declaration |
| UC15 | Search Optimization | Graph route indexing, LRU Cache with TTL, optimized search facade |
| UC16 | Business Rules & Fare Calc | Rule engine pipeline, FareBreakdown, travel class support |
| UC17 | Exception Handling | Custom exception hierarchy, global handler, structured ErrorResponse |
| UC18 | Third-Party Integration | Mock REST client, payment/SMS/ATC adapters, exponential backoff retry |

---

## 🗂️ Project Structure

```
AirlineTicketBookingApp/
└── AirlineTicketBookingApp/
    └── src/
        ├── *Demo.java              # Entry points per use case
        ├── domain/                 # Core domain models
        │   ├── airport/
        │   ├── booking/
        │   ├── checkin/
        │   ├── flight/
        │   ├── flightmanagement/
        │   ├── notification/
        │   ├── optimization/
        │   ├── payment/
        │   ├── queue/
        │   ├── rules/
        │   ├── seat/
        │   └── user/
        ├── exception/              # Custom exception hierarchy
        ├── integration/            # External adapters, REST client, DTOs
        ├── manager/                # Singleton system managers
        └── service/                # Business logic services
            ├── airport/
            ├── booking/
            ├── cancellation/
            ├── checkin/
            ├── flight/
            ├── flightmanagement/
            ├── modification/
            ├── notification/
            ├── optimization/
            ├── payment/
            ├── queue/
            ├── report/
            └── rules/
```

---

## 🚀 Getting Started

### Prerequisites

- **Java 17 or higher** — No external libraries or build tools required

### Compile All Sources

```bash
# Windows (PowerShell)
Get-ChildItem -Recurse -Filter "*.java" AirlineTicketBookingApp/src | ForEach-Object { $_.FullName } | Out-File sources.txt
javac -d out @sources.txt

# Linux / Mac
find AirlineTicketBookingApp/src -name "*.java" > sources.txt
javac -d out @sources.txt
```

### Run a Demo

```bash
# Example: Run the Booking Management demo
java -cp out BookingManagementDemo

# Example: Run Flight Search demo
java -cp out FlightSearchDemo

# Example: Run User Management demo
java -cp out UserManagementDemo
```

---

## 🌿 Branch Strategy

This repository follows a **Feature Branch Git Workflow**:

| Branch | Purpose |
|:---|:---|
| `main` | Stable, production-ready release |
| `develop` | Integration branch — all features merged here |
| `feature/UC1-user-management` | UC01 feature development |
| `feature/UC2-flight-search-discovery` | UC02 feature development |
| `feature/UC3-seat-selection` | UC03 feature development |
| `feature/UCN-*` | Feature branches for UC04–UC18 |

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes following Conventional Commits: `feat(scope): description`
4. Push and open a Pull Request targeting `develop`

---

## 📄 License

MIT License — see LICENSE file for details.
