# StudyFlow AI

StudyFlow AI is an `n8n` workflow that turns incoming academic tasks into structured study support. It listens for new assignments, analyzes attached material with AI, stores the results in Supabase, creates study plans and quizzes, and sends reminders through Telegram and Google Calendar.

<<<<<<< HEAD
## Project Purpose

This workflow is designed to help students manage academic work automatically:

- Detect assignments from `Gmail`, `Google Classroom`, or `Telegram`
- Download and inspect attached study files
- Use `Gemini` to extract topics, summaries, formulas, and questions
- Save assignment and study data in `Supabase`
- Build a study plan and quiz set automatically
- Send reminders and study sessions to `Telegram` and `Google Calendar`
- Generate weekly productivity insights and burnout alerts

## Files in This Project

- `studyflow-ai-workflow.json` — import this into `n8n`
- `README.md` — project overview and workflow explanation
- `.env.example` — environment variables and placeholder credentials
=======
>>>>>>> b58d523993c2fb9586f0664b3ca4b23c873b082c

## High-Level Workflow

The automation is organized into a few main stages:

1. **Input triggers**
   - `Gmail Trigger`
   - `Google Classroom Trigger`
   - `Telegram Bot Trigger`

2. **Assignment intake**
   - `Filter Assignment Attachments`
   - `Download File from Google Drive`

3. **AI analysis**
   - `AI Content Analyzer (Gemini)`
   - `Parse AI Response`

4. **Persistence**
   - `Store Assignment in Database`
   - `Store Generated Study Materials`

5. **Study support generation**
   - `AI Study Planner (Gemini)`
   - `Parse Study Plan`
   - `Store Study Plan in Database`
   - `AI Quiz Generator (Gemini)`
   - `Parse Quiz Questions`
   - `Store Quiz Questions`

6. **Notifications and scheduling**
   - `Create Assignment Reminder`
   - `Send Telegram Reminder`
   - `Add Study Session to Google Calendar`

7. **Ongoing monitoring**
   - `Detect Overdue Tasks`
   - `Send Overdue Alert`
   - `AI Burnout Detection (Gemini)`
   - `Store Burnout Alert`
   - `Send Burnout Warning`
   - `AI Productivity Analyzer (Gemini)`
   - `Store Productivity Report`
   - `Send Weekly Report via Telegram`

8. **Extra learning support**
   - `YouTube Lecture Summarizer (Gemini)`
   - `Store Lecture Notes`
   - `AI Exam Revision Generator (Gemini)`
   - `Store Exam Revision Materials`

## How the n8n Project Works

### 1. Assignment arrives

The workflow starts when a student task appears through one of the connected channels:

- an email in `Gmail`
- a class update in `Google Classroom`
- a bot message in `Telegram`

These triggers act as the entry points for the whole system.

### 2. File is validated and fetched

The workflow checks whether the incoming item includes a useful academic file such as a document, spreadsheet, presentation, or PDF. If it does, the file is downloaded from Google Drive for analysis.

### 3. AI extracts learning content

The `AI Content Analyzer (Gemini)` node sends the file content to Gemini and asks for structured JSON output. The workflow expects data like:

- topics
- definitions
- formulas
- summary
- difficulty level
- question sets

This turns raw assignment material into machine-usable study data.

### 4. Core records are saved

The parsed output is written to `Supabase` so the project has a durable record of:

- the assignment itself
- generated study materials
- later study plans and quizzes
- reports and alerts

This database layer makes the workflow usable beyond a single run.

### 5. Study plan is generated

After extracting content, the workflow asks Gemini to create a study schedule based on:

- topics
- difficulty
- deadline
- available study hours

The result includes a daily plan, revision timeline, and pomodoro-style study sessions.

### 6. Quiz content is generated

The workflow generates practice questions from the same assignment data. This gives the student quick revision material without manually creating notes or quizzes.

### 7. Student receives reminders

Once a plan exists, the workflow notifies the student:

- a `Telegram` message confirms the study plan or alert
- a `Google Calendar` event schedules the study session

This closes the loop between analysis and action.

### 8. Progress and wellness checks continue

The workflow also includes recurring support features:

- overdue task detection
- burnout risk analysis
- weekly productivity summaries
- exam revision material generation
- lecture summarization for video-based study

This makes the project more than an intake bot; it acts like an academic operations system for the student.

## Main Data Stored in Supabase

The workflow is structured around these tables:

- `assignments`
- `study_materials`
- `study_plans`
- `quiz_questions`
- `productivity_reports`
- `burnout_alerts`

From the workflow JSON, these tables hold the core academic and productivity output created by the automation.

## Required Services

To run the project properly, connect these services in `n8n`:

- `Google Gemini API`
- `Supabase`
- `Gmail OAuth`
- `Google Classroom OAuth`
- `Google Drive OAuth`
- `Google Calendar OAuth`
- `Telegram Bot API`

Use `.env.example` as the reference for expected variables and secrets.

## Import and Setup

### 1. Import the workflow

In `n8n`:

- create a new workflow
- choose import from file
- select `studyflow-ai-workflow.json`

### 2. Configure credentials

Create the required credentials in `n8n` and map them to the nodes used in the workflow.

### 3. Add environment values

Copy `.env.example` and fill in real values for:

- Gemini API key
- Supabase URL and key
- Google client credentials
- Telegram bot token
- n8n and database variables if self-hosting

### 4. Test each branch

Before activating the whole workflow, test:

- input triggers
- file download
- Gemini responses
- Supabase inserts
- Telegram notifications
- Google Calendar event creation

## Typical End-to-End Flow

Here is the expected project behavior in plain language:

1. A new assignment appears in email, classroom, or Telegram.
2. The workflow detects the file and downloads it.
3. Gemini analyzes the content and returns structured learning data.
4. The assignment and generated materials are stored in Supabase.
5. A personalized study plan is created.
6. Practice quiz questions are generated.
7. The student gets a reminder in Telegram.
8. A study session is added to Google Calendar.
9. Later runs monitor overdue work, burnout signals, and weekly productivity.

## Notes About the JSON Workflow

The file `studyflow-ai-workflow.json` is the main project artifact. It already defines the nodes, order, and service integrations. Update credentials and environment variables in `n8n`, but keep the workflow structure intact unless you are intentionally customizing the automation.

## Recommended Next Improvements

If you want to evolve this project further, useful upgrades would be:

- add error handling and retry branches
- validate AI JSON output before storing it
- add student-specific profiles and preferences
- split large workflows into sub-workflows
- add a dashboard on top of Supabase data

## Summary

This is an `n8n` academic automation project, not just a cost-saving template. Its real value is the workflow:

- capture assignments
- analyze content with AI
- generate study assets
- schedule and notify students
- track productivity and risk over time

That is the core flow and working model of the project.

