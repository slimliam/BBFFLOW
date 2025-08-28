# BBFFLOW
A simple job management system for my fencing business
## Vision
NailedIt App Development Milestones 
Milestone 1: AI-Powered Quote Drafting Engine 
Backend: 
1. Take incoming text descriptions of jobs and use LLM to: 
a. Query supabase services and materials tables to gather context on how to build 
the quote. (We might need a step before this to parse the incoming description to 
narrow the search queries for materials/services) 
b. Use context and description to build a quote with line items prepopulated and an 
AI summarised description. Include any images attached from services in the 
body of the description 
c. Create/store draft quote in supabase for the user to review. 
Considerations: Do we need a vector DB for faster querying on materials/services? 
Frontend: 
1. Improve on existing quote drafting UI with AI quote generation 
2. Integrate existing Voice agent with tools to be able to edit quote interactively 
a. Initial generation: Take requirements and craft them into a description 
b. Draft quote state: Ability to edit/manipulate line items via voice 
Tech Stack: Flask, Supabase, React PWA 
Milestone 2: Document parsing service and email intake 
Backend: 
1. Document parsing flask service. 
a. Build for reusability 
b. Invoice parsing - extract line items and match with materials in supabase DB 
2. Email intake 
a. Receive forwarded emails 
b. Use AI to determine type of email content (invoice, quote request, customer 
support, customer question) 
c. Funnel AI actions based on what type of email content is contained 
i. 
Quote request: Builds a draft quote 
ii. 
iii. 
Front-end: 
Customer question: If a sent quote exists, take email message and attach 
it to the communications for that quote 
Invoice: Parse invoice and extract materials from line items 
1. If a new item is present CREATE 
2. If item matches existing material, UPDATE 
1. Communication thread on email 
2. Send quote via email functionality 
3. Perhaps an email event tracking table? (not sure if necessary but could be good for 
analytics and debugging) 
Milestone 3: Voice/Video upload and Embedded widget 
Backend: 
1. Voice/Video transcription service 
a. Take voice, or extract audio from video and pass to LLM for transcription 
(whisper) 
b. Using transcribed text from audio, send to quote generation service 
c. Use supabase storage for video uploads for history on quotes (can be viewed 
internally or toggled for visibility to customer)  
2.  
Frontend: 
1. Configurable Chat widget 
a. Real Time voice agent/text based chat 
b. enable/disable voice 
c. Provide configurable tools 
i. 
Create draft quote 
ii. 
Create support item (e.g.) 
d. Provide different workflows 
i. 
Quoting workflow 
ii. 
Customer support workflow 
e. Customizable branding/styling 
f. 
Configurable positioning on screen 
Widget to be created as Webcomponent that is provided by IIFE and delivered via CDN that can 
attaces itself to position configured for screen 
Milestone 4: Quote AI fine tuning & Feedback Logging 
User Value: Fine-tune AI drafts; capture edits to fuel learning. 
Backend: 
1. Track edits on quotes to provide a comparison for fine tuning AI models to predict quote 
generation more accurately 
a. This must somehow be multi-tenanted per company as each company may have 
different ways of quoting 
Frontend: 
1. A way to view how the AI is learning to improve itself 
Milestone 5: Job Scheduling & Calendar Integration 
User Value: Avoid conflicts and keep crews on track. 
Features & Flow: 
Visual Calendar UI: 
● Next.js: Integrate FullCalendar.js or custom D3-based view 
● Flutter: Calendar widget plugin 
Auto-Populate Jobs: 
● Trigger on quote approval to create jobs entries in Supabase 
Drag-and-Drop Scheduling: 
● Front-end updates job start/end dates via Supabase real-time API 
Conflict Detection: 
● Simple constraint checks in Flask endpoint or client-side 
Tech Highlights: Next.js + FullCalendar.js, Flutter calendar plugin → Supabase real-time → 
optional Flask validation 
Milestone 6: Job Details Hub & Staff Assignment 
User Value: Centralized access to all job data; assign crews quickly. 
Features & Flow: 
Detail Pages: 
● Next.js + Flutter screens showing map (Google Maps embed), client info, scope, 
materials 
Staff CRUD & Assignment: 
● Manage staff table in Supabase; assign via multi-select UI 
Mobile Access: 
● Flutter app caches job details for offline reference 
Tech Highlights: Next.js & Flutter UIs → Supabase tables (jobs, staff, job_staff) 
Milestone 7: Purchase Order Creation & Supplier 
Management 
User Value: Automate procurement based on confirmed quotes. 
Features & Flow: 
Supplier Directory: 
● CRUD interface (Next.js/Flutter) for suppliers in Supabase 
PO Drafting: 
● Pull finalized material list from quote → generate PO lines 
Editable PO UI: 
● Adjust quantities, descriptions, add notes/part numbers 
Document Generation: 
● Flask microservice to render PO PDF (e.g., WeasyPrint or ReportLab) 
Email to Supplier: 
● Use SendGrid or SMTP integration via Flask 
Tech Highlights: Next.js/Flutter → Supabase → Flask PDF gen → SendGrid 
Milestone 8: On-Site Tracking & Invoice Processing 
User Value: Record actual labor/materials; reconcile with quotes. 
Features & Flow: 
Labor Tracking: 
● Flutter mobile "Clock In/Out" screen; store timestamps in Supabase 
Material Usage Entry: 
● Mobile form to log quantities used (pre-filled from PO) plus ad-hoc items 
Invoice Upload & Parsing: 
● Upload PDF in Next.js; send to Flask for OCR (Tesseract or commercial) 
● LLM in Flask to parse line items & map to materials table 
User Confirmation: 
● Next.js/Flutter UI to resolve any unmatched items 
Tech Highlights: Flutter clock/material screens → Supabase → Next.js PDF upload → Flask 
OCR + Gemini → Supabase reconciliation 
Milestone 9: Real-Time Profitability Computation 
User Value: Instant insight into each job's bottom line. 
Features & Flow: 
Cost Aggregation: 
● Serverless function or Flask endpoint to pull: quoted revenue, actual labor cost (hours × 
rate), actual material cost 
Profit & Margin Calculation: 
● Compute in real time; store results in job_profitability table 
API for Front-end: 
● Expose profitability data via RESTful endpoints 
UI Display: 
● Embed per-job profitability widget in Next.js/Flutter 
Tech Highlights: Supabase SQL functions or Flask compute → Supabase → Next.js/Flutter 
display 
Milestone 10: Dashboard, AI Insights & Voice-Ops 
Completion 
User Value: High-level analytics, trend spotting, and full voice control across all modules. 
Features & Flow: 
Profit Dashboard: 
● Next.js page with charts (e.g., Recharts) for job-type profitability, crew performance, 
monthly trends 
AI Feedback Loop Reports: 
● Identify consistent over/under-estimation patterns; suggest prompt tweaks 
Voice Command Full-Coverage: 
● Extend Twilio/Vapi voice intents to support: 
○ "What was the profit on X job?" 
○ "Show me my most profitable jobs this month" 
○ "Create a purchase order for job Y", etc. 
Hosting & CI/CD: 
● Deploy Next.js site to Netlify (with environment variables for Supabase, Twilio, Gemini) 
● Flutter builds distributed via preferred app stores or internal Beta 
● Flask microservices on a lightweight container (e.g., Netlify Functions or Heroku, as 
appropriate) 
Tech Highlights: Next.js + Recharts + Netlify → Flutter release → Vapi voice workflows → 
Supabase analytics 
