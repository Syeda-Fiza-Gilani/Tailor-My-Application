# Tailor My Application
               
A tool that turns a job posting link into a tailored resume and cover letter, saved to Google Docs. It has a simple landing page for the input and an n8n workflow that does the work. I built it to learn how to combine a frontend, a webhook, and AI steps into one project.  

<img width="1224" height="845" alt="Landing page screenshot" src="https://github.com/user-attachments/assets/52b010ee-0b38-4848-a447-e2d21143faee" />

<img width="1050" height="664" alt="Output screenshot" src="https://github.com/user-attachments/assets/2affea95-70c9-4904-b229-39c1ec590942" />

## How It Works
1. On the landing page, you paste a job posting link and an optional note (like "emphasize my leadership experience")
2. The form sends it to an n8n webhook
3. n8n fetches the job page and extracts the text
4. An AI step pulls out the job title, company, required skills, responsibilities, and ATS keywords
5. One AI step rewrites my base resume to match the job. Another writes a short cover letter for that company and role
6. Both are saved into a new Google Doc and moved to a Drive folder

The prompts tell the AI never to invent employers, titles, dates, or achievements. It only reorders and rewords what is already in the base resume.

## Built With
HTML, CSS, vanilla JavaScript, n8n, OpenRouter (LLM), Google Docs API, Google Drive API

## What I Learned
- Connecting a custom frontend to an n8n webhook
- Getting an LLM to return structured data I can reuse in later steps
- Writing prompts that keep the AI from making up experience
- Working with Google OAuth to create and move documents

## Files
- `index.html`: landing page with the form
- `Tailor-My-Job-Application.json`: n8n workflow export (no credentials)

## Setup
1. Import the JSON into n8n
2. Add credentials for OpenRouter, Google Docs, and Google Drive
3. In the **Prepare Candidate Profile** node, replace the placeholders with your name, contact details, tone, and full resume text
4. Set your Drive folder in the **Generate Application Document** and **Move to Drive Folder** nodes
5. In `index.html`, set `ENDPOINT_URL` to your n8n webhook production URL (until then it runs in demo mode)
6. Submit a job link and check that a new Google Doc appears

## Limitations
- LinkedIn often blocks scraping, so use a company careers page or Indeed if a link comes back empty
- It uses one hardcoded candidate profile. Supporting multiple users would need the profile to come from the form
- Check that the model name is still available in your OpenRouter account
