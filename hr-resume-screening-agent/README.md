# HR Resume Screening Agent

An n8n-based resume screening workflow that retrieves PDF resumes from Google Drive, extracts their text, generates an estimated ATS compatibility score using Google Gemini, and creates a short summary for resumes scoring above 80.

## Project Overview

The workflow supports the initial review of multiple resumes. It processes resumes one by one, asks an AI Agent to estimate an ATS compatibility score, and sends resumes with a score **greater than 80** to a second AI Agent for a concise summary.

This is an AI-assisted screening prototype. The generated score is an estimate from an LLM prompt, not a score from a certified ATS platform or a validated hiring assessment.

## Workflow

1. **Manual Trigger** — starts the workflow when `Execute workflow` is clicked.
2. **Google Drive: Search files and folders** — finds files in the configured resume folder.
3. **Google Drive: Download file** — downloads each matching file.
4. **Extract from File (PDF)** — extracts text from each PDF resume.
5. **Loop Over Items** — processes the extracted resumes individually.
6. **AI Agent + Google Gemini Chat Model** — analyzes resume content and returns a whole-number estimated ATS compatibility score from 0 to 100.
7. **Edit Fields** — converts the AI output into a number.
8. **If** — checks whether the score is greater than 80.
9. **AI Agent1 + Google Gemini Chat Model1** — for resumes that pass the threshold, generates a simple 2–3 line summary.
10. **Wait** — pauses the processing path before returning to the loop for the next item.

### Workflow logic

`Manual Trigger → Google Drive Search → Download PDF → Extract Text → Loop`

For each resume:

`AI Agent (estimated ATS score) → Convert score to number → If score > 80 → AI Agent (2–3 line summary) → Wait → Next resume`

Resumes that do not meet the threshold do not continue to the summary agent in the current workflow.

## Technologies and Integrations

- n8n
- Google Drive
- Google Gemini Chat Model
- AI Agent
- PDF text extraction
- Loop Over Items
- Conditional routing (If node)

## Key Features

- Retrieves resume files from a specified Google Drive folder.
- Downloads and extracts text from PDF resumes.
- Processes resumes individually.
- Generates an estimated ATS compatibility score between 0 and 100.
- Uses a configurable threshold: scores **above 80** continue to the summary step.
- Generates a short 2–3 line summary for resumes that pass the threshold.

## Screenshot

![HR Resume Screening Agent n8n workflow](screenshots/hr-resume-screening-workflow.webp)

## Import and Configure in n8n

1. Download or clone this repository.
2. Open your n8n instance and import `workflow/hr-resume-screening-agent.json` using **Import from File**.
3. Configure your Google Drive credentials in the Google Drive nodes.
4. Replace `REPLACE_WITH_YOUR_GOOGLE_DRIVE_FOLDER_ID` with the ID of your own resume folder.
5. Configure Google Gemini credentials for both Google Gemini Chat Model nodes.
6. Confirm that the folder contains PDF resumes you are authorized to process.
7. Review the scoring prompt, the `greater than 80` condition, and the summary prompt.
8. Test with sample resumes before using the workflow.

The workflow is exported inactive. Credentials must be configured in your own n8n instance.

## Important Limitations and Responsible Use

- The workflow extracts **PDF** files.
- The score is an LLM-generated estimate based on the prompt's requested criteria. It is not an official ATS score and may vary between runs.
- The prompt mentions comparing against a job description if one is provided, but the exported workflow does not show a separate job-description input. Configure that input explicitly if role-specific matching is required.
- The workflow shown creates summaries for scores above 80; it does not show a final hiring decision, candidate ranking dashboard, or email notification.
- Do not use an AI-generated score as the sole basis for rejecting or selecting candidates. Human review is necessary, and screening criteria should be job-related, consistent, and checked for bias.
- Only process resumes with appropriate authorization. Avoid publishing real candidate resumes or personal information.

## Learning Outcomes

- Automating file retrieval from Google Drive.
- Extracting text from PDF documents.
- Using an LLM agent for structured numeric output.
- Parsing AI output and applying conditional logic.
- Looping through multiple files in n8n.
- Generating concise summaries with a second AI Agent.
