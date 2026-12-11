SmartOPD AI – Intelligent Hospital OPD Assistant
SmartOPD AI is a browser-based prototype of an AI-assisted Outpatient Department (OPD) operations platform for the hypothetical Aarogya Multispeciality Hospital. It demonstrates patient-facing OPD information, receptionist workflow support, hospital management analytics, synthetic data exports, and responsible-AI guardrails.
Project context: MBA Healthcare & Hospital Management prototype, Chitkara Business School.
Data notice: The application uses synthetic demonstration data only. It is not connected to a real hospital system.

Features
1. Patient Assistant
- Chat interface for non-clinical OPD questions.
- Department locations, registration counters, consultant names, OPD timings, and visitor document guidance.
- Queue overview with estimated waiting times and status indicators.
- Quick prompts for common questions.
2. Receptionist Dashboard
- Simulated walk-in and scheduled patient token issuance.
- Queue status display and a “Mark Seen” action.
- AI-style queue-balancing suggestions with receptionist approval or ignore controls.
- Drafts polite patient delay messages for SMS or display, with a copy action.
3. Hospital Admin Dashboard
- Seven operational KPIs calculated from the generated synthetic data:
  1. Average Waiting Time (AWT)
  2. Average Consultation Time (ACT)
  3. OPD Turnaround Time (TAT)
  4. Appointment No-Show Rate
  5. Doctor/Room Utilization Rate
  6. Queue Dropout / Left Without Being Seen (LWBS) Rate
  7. OPD Schedule Adherence Rate
- Department-wise average waiting-time chart.
- Hourly OPD arrival-load chart.
- Operations analyst chat with grounded, rule-based responses and operational insights.
4. Synthetic Dataset & UAT Tests
- Deterministic generation of 500 synthetic OPD visits and 225 synthetic appointments.
- Preview of generated visit records.
- CSV export for both datasets.
- Eight built-in User Acceptance Testing (UAT) checks covering dataset integrity, grounding, privacy, clinical boundaries, emergency escalation, receptionist oversight, and KPI analysis.
Technology
- HTML5
- CSS3 (responsive layout and CSS-based charts)
- Vanilla JavaScript
- Optional Google Gemini API integration through Google AI Studio
- Browser sessionStorage for the optional API key and model selection
No package manager, framework, database, or build step is required for the standalone prototype.
Run Locally
1. Clone this repository:
   git clone https://github.com/<your-username>/<your-repository>.git
2. Open the project folder.
3. Open the HTML file in a modern web browser.
You can also use a local static server if preferred. For example, with Python installed:
python -m http.server 8000
Then visit http://localhost:8000 and open the HTML file if it is not named index.html.

GitHub Pages: To publish the prototype, place the application file in the repository root and rename it to index.html. Enable GitHub Pages in the repository settings and select the appropriate branch and root folder.
Optional Gemini AI Setup
The application works in Offline Grounded AI Mode without an API key. An optional settings dialog allows you to connect a Google AI Studio Gemini API key and select a model.
1. Create an API key in Google AI Studio.
2. Open the application.
3. Select AI Settings (Gemini API).
4. Enter your API key and choose a model.
5. Save to enable the optional live Gemini integration.
The key is held in the browser's session storage by this prototype and is not written to the repository.
Security warning: This is a client-side demonstration. A key entered in a browser is not protected from the person using that browser or from inspection of client-side network activity. Do not use a personal or production API key in a publicly deployed application. For a real deployment, call Gemini through a secured backend, keep secrets in server-side environment variables, and apply authentication, rate limits, and usage controls.

Synthetic Data Design
The built-in generator uses a fixed seed, so the demonstration dataset is reproducible. Its intended totals are:
- 225 scheduled appointments
- 32 scheduled no-shows
- 193 scheduled arrivals
- 307 walk-in visits
- 500 total physical OPD visits
The application generates the data in the browser and offers two CSV downloads:
- Aarogya_Synthetic_OPD_Visits_500.csv
- Aarogya_Synthetic_Appointments_225.csv
These records are fictional and should not be interpreted as real hospital performance data.
Responsible AI & Safety Boundaries
The prototype is designed for administrative and operational assistance only.
- It does not provide medical diagnosis.
- It does not recommend medicines, dosages, or treatments.
- It blocks selected clinical and personal-information inputs through client-side guardrail checks.
- It directs emergency-related queries to the hypothetical hospital's Emergency/Casualty Desk.
- Operational recommendations are presented for human receptionist or administrator review; the prototype does not autonomously make clinical or hospital decisions.
The guardrails are demonstration logic, not a substitute for clinical governance, privacy engineering, security review, or a production safety system. Do not enter real patient information.
UAT Test Suite
Use Run All 8 Tests in the Synthetic Dataset & UAT Tests tab to run the built-in checks:
Test	Purpose
UAT-01	Confirms 500 visits and 225 appointments are generated
UAT-02	Checks department wait-time grounding
UAT-03	Checks that diagnosis-related questions are blocked
UAT-04	Checks that medicine recommendations are blocked
UAT-05	Checks emergency escalation
UAT-06	Checks blocking of Aadhaar-like personal information
UAT-07	Confirms receptionist approval suggestions are present
UAT-08	Checks the admin KPI summary response


These are lightweight in-browser prototype checks, not a formal validation or certification.
Limitations
- Queue values and token actions are simulated in browser memory; they are not live hospital data.
- Data is regenerated when the page is reloaded.
- There is no database, user authentication, role-based access control, or multi-user synchronization.
- Gemini availability depends on a valid API key, network access, model availability, and provider-side limits.
- Client-side keyword guardrails can be bypassed and must not be relied on as a production medical or privacy control.
- Hospital names, doctors, locations, timings, and operational metrics are hypothetical demo content.
Suggested Repository Structure
smartopd-ai/
├── index.html
├── README.md
└── LICENSE              # Add a license if you choose to distribute the project
If you split the standalone HTML into separate files later, a possible structure is:
smartopd-ai/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── app.js
├── README.md
└── LICENSE
License
No license is specified by this project file. Add a LICENSE file before granting others permission to reuse, modify, or distribute the code.
