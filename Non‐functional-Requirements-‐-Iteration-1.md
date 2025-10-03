# Non-Functional Requirements (Iteration 1)

## 1. Mandatory Requirements (SHALL / SHALL NOT)

1. The system SHALL ensure patient data is encrypted both **in transit (TLS 1.3)** and **at rest (AES-256)**.
2. The system SHALL enforce access control so that only authorized doctors can view or query patient data.
3. The system SHALL maintain an uptime of at least **99.9%**, excluding scheduled maintenance.
4. The system SHALL provide audit logs for all file uploads, queries, and access attempts.
5. The system SHALL store credentials (passwords, API keys) securely using industry standards (e.g., **bcrypt/argon2**) and SHALL NOT store them in plain text.
6. The system SHALL recover from failures without corrupting or losing existing patient embeddings.

---

## 2. Recommended Requirements (SHOULD / SHOULD NOT)

1. The system SHOULD respond to doctor queries within **5–10 seconds** under normal load.
2. The system SHOULD process and vectorize files <50MB within **30 seconds** of upload.
3. The system SHOULD provide redundancy for critical services (database, vector store, authentication).
4. The system SHOULD provide meaningful error messages instead of generic system errors.
5. The system SHOULD include monitoring and alerting for anomalies such as high query latency or unauthorized access attempts.
6. The system SHOULD support modular updates to components (e.g., transcription service, embedding model) without downtime.
7. The system SHOULD NOT allow access tokens or sensitive keys to be exposed in logs.

---

## 3. Optional Requirements (MAY)

1. The system MAY provide a progress bar or feedback indicator for file uploads and processing.
2. The system MAY provide confidence scores or explanations alongside generated answers.
3. The system MAY include a user-friendly dashboard to visualize system health (performance, uptime, usage).
4. The system MAY support voice-based interaction for doctors (speech-to-text queries, text-to-speech answers).
5. The system MAY provide an **offline fallback mode** (caching embeddings and answers) in case of temporary network loss.
