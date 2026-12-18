Automated Resume & LinkedIn Matching System (n8n + Gemini + Neon)

An end-to-end AI automation workflow built with n8n, Google Gemini, and Neon (PostgreSQL) that extracts candidate details from emailed PDF resumes, compares them against LinkedIn profile data, calculates a consistency/matching score, and stores the structured results in a cloud database.

Architecture & Workflow

1. Email Trigger & Extraction: Monitors Gmail for incoming resume attachments, extracts text from PDFs, and parses structured fields (name, email, phone, skills, education, experience, projects) using an AI Information Extractor.
2. Database Insertion: Inserts parsed candidate records into a Neon PostgreSQL table (JSONB for structured arrays, TEXT/VARCHAR for profile details).
3. AI Profile Comparison: Uses Google Gemini with a Structured Output Parser to cross-check the resume against LinkedIn profile data, generating a matching_score (0–100) and a comparison summary.
4. Automated Score Sync: Updates the corresponding candidate row in Neon with the final matching_score.

Repository Contents

• workflow.json – Complete n8n workflow export (ready to import into any n8n Cloud or self-hosted n8n instance).
• schema.sql – PostgreSQL table definition used in Neon.
• assets/ – Screenshots of the workflow execution, AI output, and Neon database records.

How to Run Locally (Free / Self-Hosted)

1. Install and start n8n locally via npm (npx n8n) or Docker.
2. Open n8n (http://localhost:5678), create a new workflow, click ... -> Import from File, and select workflow.json.
3. Run schema.sql in your PostgreSQL / Neon database.
4. Connect your Gmail, Google Gemini API, and PostgreSQL credentials inside the respective nodes and click Execute.
