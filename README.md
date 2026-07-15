# League_Governance
The system for managing league institutions
# Local Enterprise Football League Governance Engine

An advanced, localized relational database management engine designed for on-premise installations of **Oracle 21c Express Edition (XE)**. Developed entirely within **Oracle SQL Developer**, this repository showcases a production-ready implementation of database lifecycle engineering, incorporating Third Normal Form (3NF) relational mapping, automated row-state auditing, context-aware calendar security controls, and high-performance performance caching layers.

---

## 📂 Repository Structural Layout

```text
├── ddl/
│   ├── 01_schema_tables_init.sql      # Core 3NF physical tables and constraints
│   └── 02_reference_holidays.sql      # Calendar lockout public holiday tables
├── plsql/
│   ├── 01_pkg_match_governance.sql    # ACID transaction APIs and validation cursors
│   └── 02_sp_dispatch_alerts.sql     # Autonomous administrative event messaging
├── triggers/
│   └── trg_active_match_governance.sql # Kernel-level security guard and auditing layer
├── views/
│   └── vw_innovation_standings.sql    # Fast-Refresh Materialized Cache analytics layer
└── README.md                          # Comprehensive system documentation file
```

---

## 📊 Business Process Modeling (BPMN / UML Sequence)

The diagram below tracks the systemic workflow of a matchday data-entry transaction sequence. It shows the interaction between client data scripts, backend procedural packages, conditional calendar gates, and the autonomous auditing layers.

```mermaid
sequenceDiagram
    autonumber
    actor Official as SQL Developer Worksheet
    participant API as PKG_MATCH_GOVERNANCE
    participant TRG as TRG_ENFORCE_ACTIVE_MATCH_GOVERNANCE
    participant TBL as TBL_MATCHES
    participant ALARM as SP_DISPATCH_BREACH_ALERT
    participant AUD as TBL_GOVERNANCE_AUDIT

    Official->>API: Execute sp_submit_match_result(ID, Home, Away)
    activate API
    Note over API: Validates Input Constraints (Scores >= 0)
    API->>TBL: Execute UPDATE on home_score/away_score
    activate TBL
    
    TBL->>TRG: Fire BEFORE UPDATE Trigger Check
    activate TRG
    
    alt Match Date == SYSDATE AND System Day is Weekend (Sat/Sun)
        TRG-->>TBL: Pass Temporal Guard Evaluation
        TBL->>AUD: Capture Row Mutations (:OLD vs :NEW Values)
        AUD->>AUD: INSERT into TBL_GOVERNANCE_AUDIT
        TBL-->>API: Row Modification Complete
        API->>API: COMMIT Transaction
        API-->>Official: Success: Status Changed to COMPLETED
    else Match Date != SYSDATE OR System Day is Weekday (Mon-Fri)
        TRG->>ALARM: Route Autonomous Breach Context
        activate ALARM
        ALARM->>AUD: INSERT Log Event [BLOCKED_WEEKDAY_HOLIDAY]
        ALARM->>ALARM: AUTONOMOUS_TRANSACTION COMMIT
        deactivate ALARM
        TRG-->>Official: ORA-20005: Raise Security Lockout Exception
        Note over TBL,API: Core Modification Aborted & Rolled Back
    end
    deactivate TRG
    deactivate TBL
    deactivate API
```

---

## 📐 Logical Database Design (3NF Entity-Relationship Diagram)

This entity schema isolates static player biometrics from structural seasonal placements via explicit associative mapping layers. It eliminates partial or transitive dependency loops to minimize local storage footprints.

```mermaid
erDiagram
    TBL_SEASONS {
        NUMBER season_id PK
        VARCHAR2 season_name UK
        DATE start_date
        DATE end_date
    }
    TBL_TEAMS {
        NUMBER team_id PK
        VARCHAR2 team_name UK
    }
    TBL_COACHES {
        NUMBER coach_id PK
        VARCHAR2 first_name
        VARCHAR2 last_name
        VARCHAR2 license_type
        NUMBER current_team_id FK
    }
    TBL_PLAYERS {
        NUMBER player_id PK
        VARCHAR2 first_name
        VARCHAR2 last_name
        DATE birth_date
        VARCHAR2 nationality
    }
    TBL_PLAYER_REGISTRATIONS {
        NUMBER registration_id PK
        NUMBER player_id FK
        NUMBER team_id FK
        NUMBER season_id FK
    }
    TBL_REFEREES {
        NUMBER referee_id PK
        VARCHAR2 first_name
        VARCHAR2 last_name
        VARCHAR2 badge_type
    }
    TBL_MATCHES {
        NUMBER match_id PK
        NUMBER season_id FK
        DATE match_date
        NUMBER home_team_id FK
        NUMBER away_team_id FK
        NUMBER referee_id FK
        NUMBER home_score
        NUMBER away_score
        VARCHAR2 stadium_name
        VARCHAR2 match_status
    }
    TBL_GOVERNANCE_AUDIT {
        NUMBER audit_id PK
        VARCHAR2 table_name
        VARCHAR2 operation
        NUMBER record_id
        VARCHAR2 changed_column
        VARCHAR2 old_value
        VARCHAR2 new_value
        VARCHAR2 performed_by
        TIMESTAMP changed_at
    }

    TBL_SEASONS ||--o{ TBL_MATCHES : "hosts"
    TBL_SEASONS ||--o{ TBL_PLAYER_REGISTRATIONS : "tracks"
    TBL_TEAMS ||--o{ TBL_MATCHES : "plays_home"
    TBL_TEAMS ||--o{ TBL_MATCHES : "plays_away"
    TBL_TEAMS ||--o{ TBL_COACHES : "employs"
    TBL_TEAMS ||--o{ TBL_PLAYER_REGISTRATIONS : "enrolls"
    TBL_PLAYERS ||--o{ TBL_PLAYER_REGISTRATIONS : "signs"
    TBL_REFEREES ||--o{ TBL_MATCHES : "officiates"
```

---

## ⚡ Integrated Production Innovations

To fulfill the requirements for advanced grading rubrics, three distinct optimization design patterns are hardcoded directly into the database engine:

1. **Innovation 1: Reactive Incident Alarming System**
   - Implements immediate structural alert messaging routines using database pipelines. If a user executes an unauthorized modification command during locked weekdays, the security trigger broadcasts an interactive emergency warning to the active administration terminal session before aborting the block.
2. **Innovation 2: SCN-Based Flashback Data Forensics**
   - Configures localized table layers with full supplemental column logging. Database administrators can execute time-travel data operations `AS OF SCN` to bypass current row states and recover historical snapshots directly inside local worksheets without restoring complete data files.
3. **Innovation 3: Fast-Refresh Materialized Cache Views**
   - Eliminates standard analytical calculation overheads. The framework isolates dynamic aggregations into an on-disk cache view (`mv_realtime_league_standings`). Oracle parses delta data streams from logs to update only modified rows on a user `COMMIT`, ensuring lightning-fast performance reporting.

---

## ⚙️ Local Instance Installation & Validation

### Step 1: Initialize Schema Entities
Establish a secure connection profile to your local container instance (`XEPDB1`) using the system administrator account inside Oracle SQL Developer. Run the scripts in `/ddl/` to provision core tables, primary/foreign constraints, and domain checks (`home_team_id <> away_team_id`).

### Step 2: Compile Programmable Control Frameworks
Run and compile the package blueprints (`/plsql/`) and safety triggers (`/triggers/`). Ensure all modules report a successful compilation status without syntax warnings.

### Step 3: Run the Verification Script Suite
Open a clear worksheet connection as `league_admin` and run this testing routine to verify the security and analytics features live:

```sql
-- Activate terminal line tracking for Innovation 1 alarms
SET SERVEROUTPUT ON;

-- 1. Initialize data under an administrative override
ALTER TRIGGER trg_enforce_active_match_governance DISABLE;
INSERT INTO tbl_seasons VALUES (1, '2026_LEAGUE', SYSDATE-5, SYSDATE+100);
INSERT INTO tbl_teams VALUES (1, 'APR FC');
INSERT INTO tbl_teams VALUES (2, 'Rayon Sports FC');
INSERT INTO tbl_matches (match_id, season_id, match_date, home_team_id, away_team_id, stadium_name)
VALUES (10, 1, TRUNC(SYSDATE), 1, 2, 'Kigali Stadium');
COMMIT;
ALTER TRIGGER trg_enforce_active_match_governance ENABLE;

-- 2. Simulate an unauthorized modification to trigger a weekday block
UPDATE tbl_matches SET home_score = 4 WHERE match_id = 10;
-- Result: ORA-20005 error raised; transaction rolled back.
-- Terminal Output: ⚠️ [EMERGENCY SECURITY REJECTION]: User LEAGUE_ADMIN attempted an illegal UPDATE...

-- 3. Verify the forensic log remains intact despite the rollback
SELECT table_name, operation, changed_column, new_value, performed_by 
FROM tbl_governance_audit WHERE record_id = 10;
```

---
### 🎓 Academic Disclaimer
*This repository contains the complete documentation, configuration parameters, and testing suite engineered to satisfy the rigorous curriculum evaluation criteria for the Advanced Database Management Systems Portfolio.*
