# Functional Requirements (Iteration 2)

## 1. Mandatory Requirements (SHALL / SHALL NOT)

1. The system **SHALL** allow doctors to upload patient files in multiple formats (PDF, text, audio, email attachments, FTP).  
2. The system **SHALL** extract text from uploaded files and convert it into a machine-readable format.  
3. The system **SHALL** transcribe audio files into text before vectorization.  
4. The system **SHALL** convert all extracted text into vector embeddings.  
5. The system **SHALL** store vector embeddings in a secure and searchable vector database such as Pinecone.  
6. The system **SHALL** allow doctors to submit natural language queries in English.  
7. The system **SHALL** retrieve the most relevant document chunks from the vector database.  
8. The system **SHALL** generate answers based on retrieved context, feed it to LLM, and return them to the doctor as natural language.  
9. The system **SHALL** reference the source documents in its responses.  
10. The system **SHALL** enforce access control so that only authorized doctors can view a given patient’s files.  
11. The system **SHALL NOT** expose raw patient data in logs.  
12. The system **SHALL** regularly dispose of the patient files; files should only be stored in the system as authorized by the patient.  
13. The system **SHALL NOT** store passwords in plain text.  

---

## 2. Recommended Requirements (SHOULD / SHOULD NOT)

14. The system **SHOULD** support ingestion from external data sources such as secure email servers and FTP automatically.  
15. The system **SHOULD** handle multilingual medical files and queries.  
16. The system **SHOULD** provide explanations or confidence scores alongside generated answers.  
17. The system **SHOULD** support incremental updates (adding new patient files without reprocessing all old files).  
18. The system **SHOULD NOT** return answers without citing at least one supporting source.  

---

## 3. Optional Requirements (MAY)

19. The system **MAY** allow doctors to interact with the bot via voice (speech-to-text and text-to-speech).  
20. The system **MAY** visualize extracted patient data (e.g., charts, timelines, or summary dashboards).  
21. The system **MAY** allow integration with hospital Electronic Health Record (EHR) systems.  
22. The system **MAY** provide alerts or notifications when new patient data is ingested.  
23. The system **MAY** include multi-modal support (e.g., X-ray/scan images via image embeddings).  
