# Functional Requirements List – Final

## 1. Mandatory Requirements (SHALL / SHALL NOT)

1. The system SHALL allow doctors and patients to upload medical files in multiple formats including lab reports (PDF/text), medical images (PNG/JPG/DICOM), and audio recordings (MP3/WAV).
2. The system SHALL extract text from uploaded files and convert it into a machine-readable format.
3. The system SHALL transcribe audio files into text before vectorization.
4. The system SHALL convert all extracted text into vector embeddings.
5. The system SHALL store vector embeddings in a secure and searchable vector database such as MongoDB.
6. The system SHALL allow doctors to submit natural language queries in English.
7. The system SHALL retrieve the most relevant document chunks from the vector database.
8. The system SHALL generate a single unified AI summary that combines information from all uploaded sources.
9. The system SHALL reference the name and hyperlink of the source documents in its responses.
10. The system SHALL anonymize patient identifiers before saving or processing any uploaded files.
11. The system SHALL enforce access control so that only authorized doctors can view a given patient’s files.
12. The system SHALL NOT expose raw patient data in logs.
13. The system SHALL regularly dispose of patient files; files shall only be stored as authorized by the patient.
14. The system SHALL NOT store passwords in plain text.
15. The system SHALL display a confirmation message after each successful upload or update operation.
16. The system SHALL support multi-modal processing (text, audio, X-ray or scan images and medical images) as a core feature.

## 2. Recommended Requirements (SHOULD / SHOULD NOT)

1. The system SHOULD support ingestion from external data sources such as secure email servers and FTP automatically.
2. The system SHOULD provide explanations or confidence scores alongside generated answers.
3. The system SHOULD support incremental updates (adding new patient files without reprocessing all existing records).
4. The system SHOULD NOT return answers without citing at least one supporting source.
5. The system SHOULD allow doctors to export summaries as PDF files for offline review.
6. The system SHOULD include basic search filters (by date, patient ID, or file type) to simplify document retrieval.

## 3. Optional Requirements (MAY)

1. The system MAY allow doctors to interact with the bot via voice (speech-to-text and text-to-speech).
2. The system MAY visualize extracted patient data (charts, timelines, dashboards).
3. The system MAY integrate with hospital Electronic Health Record (EHR) systems.
4. The system MAY provide alerts or notifications when new patient data is ingested.
5. The system MAY include advanced multi-modal support (e.g., X-ray or scan image embeddings) for richer analysis.
