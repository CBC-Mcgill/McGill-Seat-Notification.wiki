Welcome to the McGill-Seat-Notification wiki!

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Course Notifier — Ticket Summary &amp; Dependency Map</h1>
<hr>
<h2>Ticket Summary</h2>

ID | Title | Label | Priority | Depends On
-- | -- | -- | -- | --
S-001 | Repo setup, folder structure, branch protection | ci-cd | High | —
S-002 | CI pipeline — lint and test on PRs | ci-cd | High | S-001
S-003 | Deploy backend to Railway/Render | ci-cd | High | B-001–B-008
S-004 | Deploy frontend to Vercel | ci-cd | High | F-001–F-004, S-003
B-001 | Backend scaffold — FastAPI + deps | backend | High | S-001
B-002 | Database schema + models | backend | High | B-001
B-003 | API: GET /courses | backend | High | B-002
B-004 | API: POST /subscribe | backend | High | B-002
B-005 | API: GET /unsubscribe (tokenized) | backend | High | B-002
B-006 | Course availability polling engine | backend | High | B-002, B-007, B-008
B-007 | Research + implement course data source | backend | High | B-001
B-008 | Email notification service integration | backend | High | B-001
F-001 | Frontend scaffold — React + routing | frontend | High | S-001
F-002 | Design mockups — all screens | frontend | High | —
F-003 | Landing page | frontend | High | F-001, F-002
F-004 | Course search + subscription form | frontend | High | F-001, B-003, B-004
F-005 | Unsubscribe confirmation page | frontend | Medium | F-001, B-005
F-006 | QR code — print-ready asset | frontend | Low | S-004


<hr>
<h2>Dependency Map</h2>
<pre><code>S-001 (repo setup)
├── S-002 (CI pipeline)
├── B-001 (backend scaffold)
│   ├── B-007 (course data source) ──────────────┐
│   ├── B-008 (email service) ───────────────────┤
│   └── B-002 (DB schema)                        │
│       ├── B-003 (GET /courses)                 │
│       ├── B-004 (POST /subscribe)              ▼
│       ├── B-005 (GET /unsubscribe)    B-006 (polling engine)
│       └────────────────────────────────────────┘
│                                                 │
│                                        S-003 (deploy backend)
│                                                 │
└── F-001 (frontend scaffold)                     │
    ├── F-002 (design mockups)                    │
    ├── F-003 (landing page) ◄── [F-002]          │
    ├── F-004 (search/subscribe form)             │
    └── F-005 (unsubscribe page)                  │
                                                  ▼
                                        S-004 (deploy frontend)
                                                  │
                                                  ▼
                                        F-006 (QR code)
</code></pre>
<hr>
<h2>By Priority</h2>
<h3>🔴 High</h3>
<p>S-001, S-002, S-003, S-004, B-001, B-002, B-003, B-004, B-005, B-006, B-007, B-008, F-001, F-002, F-003, F-004</p>
<h3>🟡 Medium</h3>
<p>F-005</p>
<h3>🟢 Low</h3>
<p>F-006</p>
<hr>
</ol></body></html><!--EndFragment-->
</html>