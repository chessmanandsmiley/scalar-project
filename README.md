# scalar-project
Bolo Report
A voice-first fieldwork assistant for frontline workers in India
Speak your visit in Telugu, Kannada, Hindi or English. Review a structured report. Confirm. Done in minutes.
1. Problem and solution
The problem--
Community health workers, agricultural field staff and local service workers visit households and villages every day.
After each visit they must write or type reports on small phone screens, often in English or form-heavy apps.
Reports are delayed, details are forgotten and follow-ups are missed. Time spent on paperwork is time not spent in
the field.
The solution----
The worker picks a language and report type, taps one large mic button and describes the visit in their own words,
including mixed-language sentences.
The app shows the transcript and organises it into fields: visit details, observations, actions taken, follow-up
required and follow-up date.
It never invents facts. If something is missing, it asks one simple question at a time, and the worker can answer "I
do not know".
The worker edits, then confirms. Nothing is submitted automatically. Reports are saved as draft or confirmed, with
search and date filters.
2. Who it is for
Primary users--
Frontline health workers such as ASHA workers, Anganwadi workers and ANMs: roughly a million or more people
in India (approximate, to be verified against official data).
Agricultural extension and field staff, and other local service workers who record household or farm visits.
Secondary users--
Supervisors and programme officers who receive more complete and timely reports.
Households served, whose follow-ups are tracked more reliably.
Where we start
A small pilot of about 100 workers in two districts, in one or two languages, then scale language by language.
3. What it depends on----
Speech recognition: the browser Web Speech API (Chrome and Edge). It is free, supports Telugu, Kannada,
Hindi and English, and accuracy varies with noise and accent. Typing always works as a fallback.
AI model (optional): a language model such as Claude structures the transcript. If no key is set, the app uses
built-in rule-based extraction and shows "AI key not set". If model costs rise or the service stops, the app keeps
working with the rules, and the model can be swapped.
Hosting and data: a small Node.js server with a JSON-file database, started with docker compose and no secret
keys. A production version would use a managed database, login and consent for health data.
Accuracy and trust: low-confidence speech is flagged, nothing is silently changed, and every report needs worker
confirmation.
Connectivity: offline draft saving is planned for areas with weak signal.
4. Launch plan----
Phase 1, pilot: partner with an NGO or district health office to try it with about 100 workers in two districts. Measure
time per report, same-day reporting, completeness and how often workers edit AI fields.
Phase 2, improve: add more dialects, offline mode, supervisor dashboard and export of confirmed reports.
Phase 3, grow: expand by language and state, through supervisors and training sessions, with worker champions
in each block.
Reaching first users: field demos, a short voice-based training video in local languages, and WhatsApp groups of
workers.
Sustainability: free for workers, with a per-programme licence for NGOs and government programmes.
Bolo Report: spend less time writing reports, more time with people.
