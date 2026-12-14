# Requirements and Setup

## Services and credentials

- An n8n instance.
- A Google Drive account with access to the folder containing the resumes.
- Google Gemini API credentials configured in n8n for both model nodes.
- PDF resumes in the configured Google Drive folder.

## Nodes present in the workflow export

- Manual Trigger
- Google Drive — Search files and folders
- Google Drive — Download file
- Extract from File — PDF
- Loop Over Items
- AI Agent — estimated ATS score
- Google Gemini Chat Model
- Edit Fields
- If — score greater than 80
- AI Agent1 — short resume summary
- Google Gemini Chat Model1
- Wait

## Configuration checklist

1. Import `workflow/hr-resume-screening-agent.json` into n8n.
2. Add your own Google Drive credentials to both Google Drive nodes.
3. Set the Google Drive folder ID in the Search files and folders node.
4. Add Google Gemini credentials to both Google Gemini Chat Model nodes.
5. Check that the source files are PDFs and that their text can be extracted.
6. Review the scoring prompt and threshold (`output > 80`).
7. Review the summary prompt (2–3 lines).
8. Test the workflow with sample resumes before using real candidate data.

## Input and output behaviour

- Input: PDF resume files located in the configured Google Drive folder.
- Intermediate processing: extracted resume text and an estimated numeric score from 0 to 100.
- Summary path: only scores greater than 80 are sent to the second AI Agent for a 2–3 line summary.

The exported workflow does not show a separate job-description input or a persistent report/export destination.

## Privacy and responsible use

- Do not commit real resumes, candidate personal data, API keys, OAuth tokens, or credentials to a public repository.
- Use only resumes you are authorized to process.
- Treat AI-generated scores and summaries as decision-support information, not final hiring decisions.
- Have a human reviewer assess candidates using consistent, job-related criteria.
