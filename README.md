# Course Booking AI Support Agent (n8n)

An automated AI customer support workflow built with **n8n** for a training center. The agent interacts with prospective students via chat to answer course questions strictly from a Google Sheets catalog, send detailed course syllabi over Gmail, and schedule center visits in Google Calendar with human-in-the-loop confirmation.

## Key Features

- **Zero-Hallucination Course Q&A:** Queries a live `Courses` Google Sheet (`course_id`, `course_name`, `description`, `content`, `duration`, `price`, `start_date`, `instructor`, `seats_available`) and answers strictly from available data without inventing details.
- **Automated Email Brochures:** Collects the user's email address on request and dispatches a formatted email via Gmail containing the exact course name, syllabus content, duration, price, and start date.
- **Two-Step Center Visit Booking:**
  1. Collects the visitor's **Full Name**, **Email**, **Phone Number**, **Preferred Date**, and **Preferred Time**.
  2. Checks **Google Calendar** availability for conflicts.
  3. Summarizes the details and requires **explicit user confirmation** before creating the Calendar event and appending the record to the `Appointments` tab in Google Sheets.

## Architecture & Tech Stack

- **Orchestration:** n8n (AI Agent Tool-Calling Workflow)
- **LLM & Memory:** Chat Model + Window Buffer Memory (10-turn context window)
- **Knowledge Base & Booking Log:** Google Sheets (`Courses` & `Appointments` tabs)
- **Scheduling:** Google Calendar (`Get Many` availability check + `Create` event)
- **Email Delivery:** Gmail (`Send a Message`)

## Setup & Installation

### 1. Google Sheets Setup
Create a Google Sheet named `Training_Center_DB` with two tabs:
- **`Courses`:** `course_id`, `course_name`, `description`, `content`, `duration`, `price`, `start_date`, `instructor`, `seats_available` (populate with at least 5 courses).
- **`Appointments`:** `booking_id`, `customer_name`, `email`, `phone`, `appointment_date`, `appointment_time`, `status`.

### 2. Import Workflow into n8n
1. Open your n8n instance and create a new workflow.
2. Click the top-right menu (`...`) → **Import from File** → select `workflow/course_booking_agent.json`.
3. Configure your credentials in each node:
   - **Chat Model** (Gemini / Groq / OpenAI)
   - **Google Sheets OAuth2** (link `Courses` and `Appointments` nodes to your sheet)
   - **Google Calendar OAuth2**
   - **Gmail OAuth2**
4. Ensure the AI Agent **System Message** is set to **Expression** mode so `{{ $now }}` resolves dynamically.

## Example Test Prompts

- **Course Inquiry:** *"What courses do you offer, and how much does the Python course cost?"*
- **Email Request:** *"Can you email me the details for the AI Automation course?"*
- **Center Visit:** *"I'd like to visit the center next Tuesday at 2 PM."*
