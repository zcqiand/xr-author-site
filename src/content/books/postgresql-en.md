---
{
  "slug": "postgresql",
  "lang": "en",
  "title": "PostgreSQL DBA in Practice: A Transition Guide from Developer to Database Expert",
  "subtitle": "MySQL comparison-based learning + two production projects, mastering production-grade DBA skills",
  "series": "backend",
  "asin": "B0HVXFMQPM",
  "market": "com",
  "format": "kindle",
  "paperbackAsin": "B0HV81M6H2",
  "buyLinks": [],
  "onSale": true,
  "cover": "/covers/postgresql-en.jpg",
  "description": "In 2019, I led a database migration project for an e-commerce platform — moving from MySQL to PostgreSQL. The team included experienced MySQL DBAs as well as developers with two years on the job who wrote solid SQL. I expected the migration to go quickly; it ended up taking three months. The problem wasn't the migration tooling — it was the cognitive gap.",
  "faq": [],
  "toc": [
    {
      "part": "Volume 1　Getting Started and Fundamentals",
      "items": [
        "Chapter 1　Understanding the DBA Role: Why You Need to Transition from Developer to Database Expert",
        "Chapter 2　Setting Up Your First PostgreSQL Environment: Which of the Three Installation Methods Should You Choose?",
        "Chapter 3　Understanding PostgreSQL's Internal Structure: Process Architecture and Memory Architecture",
        "Chapter 4　Getting the Data in Place: Designing and Managing Databases and Schemas",
        "Chapter 5　SQL in Practice: The DBA Fundamentals from Creating Tables to Complex Queries",
        "Chapter 6　Mastering Advanced Data Types: The Design Freedom of JSONB, Arrays, and Range Types",
        "Chapter 7　Guarding the First Gate: Users, Roles, and Privilege Management",
        "Chapter 8　The DBA's Swiss Army Knife: Using psql and pgAdmin Efficiently",
        "Chapter 9　Database Migration: MySQL to PostgreSQL in Practice"
      ]
    },
    {
      "part": "Volume 2　Core Operations",
      "items": [
        "Chapter 10　Making the Database Faster: Server Configuration and Parameter Tuning in Practice",
        "Chapter 11　The Art of Connection Management: PgBouncer Connection Pooling in Practice",
        "Chapter 12　Understanding WAL: The Transaction Log Is the Database's Lifeline",
        "Chapter 13　Buying Insurance for Your Data: Backup Strategy Design and Practice",
        "Chapter 14　Point-in-Time Recovery (PITR)",
        "Chapter 15　Locking Down the Database: SSL/TLS Encryption and Network Security",
        "Chapter 16　Who Touched the Data: Auditing and Compliance (pgAudit)",
        "Chapter 17　The Cost of MVCC: Table Bloat and VACUUM Cleanup",
        "Chapter 18　Automated Operations: Let Shell Scripts Take the Night Shift for You"
      ]
    },
    {
      "part": "Volume 3　Performance and High Availability",
      "items": [
        "Chapter 19　Reading the Mind of a Query: EXPLAIN Execution Plan Analysis in Practice",
        "Chapter 20　Index Design: The Right Way to Make Queries Ten Times Faster",
        "Chapter 21　Table Join Strategies and Query Rewriting: Making Complex Queries Fly",
        "Chapter 22　Making the Optimizer Smarter: Statistics and Planner Tuning",
        "Chapter 23　Locks and Concurrency Control: Understanding PG's Lock Mechanisms with Hands-On Troubleshooting",
        "Chapter 24　The Foundation of Data Synchronization: Streaming Replication Principles and Setup",
        "Chapter 25　Patroni High-Availability Clusters: Keeping the Database \"Always On\"",
        "Chapter 26　Read/Write Splitting and Load Balancing: PgBouncer and HAProxy in Practice",
        "Chapter 27　When Failure Strikes: Failover and Automatic Recovery"
      ]
    },
    {
      "part": "Volume 4　Advanced Operations and Hands-On 1: The Inspection Business System",
      "items": [
        "Chapter 28　A New Approach to Cross-Database Synchronization: Logical Replication and Data Distribution",
        "Chapter 29　Table Partitioning Strategies: When Your Orders Table Holds Hundreds of Millions of Rows",
        "Chapter 30　Expanding Your Arsenal: The Extension Ecosystem and Extension Development",
        "Chapter 31　Monitoring and Alerting: The Production DBA's First Line of Defense",
        "Chapter 32　Troubleshooting Like a Detective: A Production Fault Diagnosis Methodology",
        "Chapter 33　Practice Begins: Database Architecture Design for the Testing Business System",
        "Chapter 34　Hands-On 1: JSONB Extension Fields and Partitioned Design for Inspection Data",
        "Chapter 35　State Transitions and Transaction Consistency: Designing the Report Flow State Machine",
        "Chapter 36　Hands-On 1 Wraps Up: Delivering Deployment and Acceptance of the Inspection Business System"
      ]
    },
    {
      "part": "Volume 5　Hands-On 2: Identity Platform High Availability",
      "items": [
        "Chapter 37　Hands-On 2 Opens: Compliance Analysis and Disaster-Recovery Architecture Design for the SaaS Identity Platform",
        "Chapter 38　Hands-On 2, Chapter 2: The Data Security Three-Piece Toolkit of the Identity Platform",
        "Chapter 39　Hands-On 2, Chapter 3: Token Data Consistency and Cross-Site Replication",
        "Chapter 40　Hands-On 2, Chapter 4: End-to-End Load Testing and Fault Drills",
        "Chapter 41　Hands-On 2, Chapter 5: Operations Automation and the SOP Manual",
        "Chapter 42　Finale: The DBA Competency Model and Career Paths"
      ]
    }
  ],
  "sample": [
    {
      "heading": "1.2　What a DBA Actually Does: Three Roles and a Capability Map",
      "lang": "mermaid",
      "code": "graph TB\n    subgraph DBA_Capability_Model[\"DBA Capability Model\"]\n        DevDBA[\"Development DBA<br/>Table design / SQL optimization / Data modeling\"]\n        AppDBA[\"Application DBA<br/>Slow query analysis / Backup & recovery / Privilege management / Monitoring & alerting\"]\n        InfraDBA[\"Infrastructure DBA<br/>HA architecture / Storage planning / Disaster recovery / Ops automation\"]\n    end\n\n    DevDBA --- AppDBA\n    AppDBA --- InfraDBA\n    DevDBA --- InfraDBA\n\n    DevDBA -->|Core skills| SQL[\"Advanced SQL<br/>Index design<br/>ORM tuning\"]\n    AppDBA -->|Core skills| OPS[\"Linux operations<br/>Backup strategy<br/>Monitoring solutions\"]\n    InfraDBA -->|Core skills| HA[\"Streaming replication / Patroni<br/>PITR<br/>Storage planning\"]\n\n    style DevDBA fill:#E3F2FD,stroke:#1565C0\n    style AppDBA fill:#FFF3E0,stroke:#E65100\n    style InfraDBA fill:#E8F5E9,stroke:#2E7D32"
    },
    {
      "heading": "1.2　What a DBA Actually Does: Three Roles and a Capability Map",
      "lang": "text",
      "code": "\nFigure 1-1　The DBA capability model: skill boundaries and overlaps of the three roles\n\nThe overlapping areas of the three roles in the figure are exactly the core territory this book will help you cover—growing from a development DBA into an application DBA while acquiring the core capabilities of an infrastructure DBA. After finishing this book, you will be able to independently own the PostgreSQL database of a mid-sized production environment.\n\nA key insight: the three roles are not a \"junior–mid–senior\" promotion ladder. Many veteran DBAs spend their entire careers deep in the application layer or the infrastructure layer. Which direction you choose depends on your interests and your company's needs, but you must know where the boundaries of the three roles lie—so that when problems arise, you know whom to turn to and what to learn.\n\n## 1.3　PostgreSQL vs. MySQL: Five Differences You Must Know\n\n<!-- src:kp-001-04 -->\n\nIf you have MySQL experience, good news—you already have a foundational understanding of relational databases, and many concepts transfer directly. But PostgreSQL and MySQL differ in some fundamental ways at the architecture level, and those differences directly affect how you operate, how you troubleshoot, and which tools you choose. Even if you are starting PostgreSQL from scratch, this section matters just as much—it explains what PostgreSQL's design philosophy is and why it took a different path from MySQL.\n\nThe five core differences are as follows (Table 1-1).\n\nTable 1-1　Five core differences between PostgreSQL and MySQL\n\n| Dimension                  | PostgreSQL                                                                                              | MySQL                                                                                                     |\n| -------------------------- | ------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |\n| **Concurrency control / MVCC** | Snapshot isolation based on MVCC; UPDATE inserts a new row version (tuple), and old versions are reclaimed by VACUUM | InnoDB also uses MVCC, but manages old versions through undo log rollback segments, cleaned up by a background purge thread |\n| **Data types**       | Rich native types such as JSONB, arrays (ARRAY), ranges (RANGE), UUID, and network addresses (INET/CIDR) | JSON support available since 5.7; no native array/range types, so handling falls to the application layer  |\n| **Extension ecosystem** | The Extension mechanism is a first-class citizen: pg_stat_statements, pgAudit, PostGIS, Citus, and more integrate deeply with the kernel | The plugin system centers on storage engines (InnoDB/MyISAM/NDB); feature extensions mostly rely on external tools or proxies |\n| **Replication**      | Physical streaming replication + logical replication, both built in; WAL is the sole source of logs `<!-- src:kp-001-01 -->` | Primary-standby replication relies on a dual-log system of binlog (logical log) + redo log (physical log); Group Replication available since 5.7 |\n| **License**          | PostgreSQL License (BSD-like); free to use, modify, and distribute with no commercial restrictions `<!-- src:kp-001-01 -->` | GPL license; derivative works must be open-sourced; MySQL Enterprise Edition requires a paid license       |\n\nOf these five differences, the one with the greatest impact on your daily operations is the first—**the different MVCC implementations give rise to PostgreSQL's distinctive \"table bloat\" problem**. PostgreSQL's UPDATE does not modify a row in place; it inserts a new tuple, and the old row keeps occupying disk space until VACUUM cleans it up. On a table with heavy UPDATE traffic, if autovacuum is misconfigured, the table grows ever larger and queries grow ever slower. This problem does not exist in MySQL—InnoDB's purge mechanism reclaims old versions directly in the undo log, and data pages get reused. `<!-- src:kp-001-01 -->`\n\n**So which path should you take?** See Figure 1-2; the decision tree below helps you quickly locate yourself based on your background.\n\n```mermaid\nflowchart TD\n    START[What is your background?] --> Q1{Do you already have DBA experience?}\n\n    Q1 -->|No, I am a developer| Q2{Which database do you mainly use?}\n    Q1 -->|Yes, I am a MySQL DBA| PATH_B[Path B: MySQL DBA → PG DBA]\n    Q1 -->|No, but I want to dive in| PATH_C[Path C: Zero background → PG DBA]\n\n    Q2 -->|MySQL| PATH_A1[Path A1: Developer + MySQL<br/>→ Focus on PG-specific differences<br/>MVCC/VACUUM/JSONB/streaming replication]\n    Q2 -->|Other or none| PATH_A2[Path A2: Developer, no DB background<br/>→ Start from SQL basics<br/>and learn PG operations in parallel]\n\n    PATH_B --> TIP_B[Core transition tasks:<br/>1. undo log → MVCC/VACUUM<br/>2. binlog → WAL<br/>3. GRANT → ROLE inheritance<br/>4. Storage engine differences → single storage engine]\n\n    PATH_C --> TIP_C[Strength: no legacy baggage<br/>Challenge: must build DBA thinking<br/>and the PG tech stack at the same time<br/>Advice: learn SQL first, then operations]\n\n    style START fill:#E3F2FD,stroke:#1565C0\n    style PATH_B fill:#FFF3E0,stroke:#E65100\n    style PATH_C fill:#E8F5E9,stroke:#2E7D32\n    style PATH_A1 fill:#FCE4EC,stroke:#C62828\n    style PATH_A2 fill:#F3E5F5,stroke:#6A1B9A"
    }
  ],
  "caseRepo": "https://github.com/zcqiand/postgresql-dba-book",
  "caseRepos": [
    {
      "url": "https://github.com/zcqiand/lab-management-system-springboot",
      "label": {
        "en": "Lab management system — the PostgreSQL database behind it",
        "zh": "实验室管理系统——其背后的 PostgreSQL 数据库"
      }
    },
    {
      "url": "https://github.com/zcqiand/saas-identity-platform-springboot",
      "label": {
        "en": "SaaS identity platform — the PostgreSQL database behind it",
        "zh": "SaaS 身份认证平台——其背后的 PostgreSQL 数据库"
      }
    }
  ],
  "videos": []
}
---
> PostgreSQL DBA in Practice: A Transition Guide from Developer to Database Expert — MySQL comparison-based learning + two production projects, mastering production-grade DBA skills

(Detailed page content is filled in the content batch.)

Buy: https://www.amazon.com/dp/B0HVXFMQPM