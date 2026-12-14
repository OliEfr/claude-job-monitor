# Run log

## 2026-10-20 (initial comprehensive search)
37 openings recorded. Checked with no relevant robotics PhD intern posting open:
- Intrinsic (Greenhouse board: no intern roles)
- Toyota Research Institute (only non-robotics interns: causal reasoning, driving world models)
- Sony AI (only audio ML intern)
- Disney Research (Zurich Studio Intern postings, graphics/motion — not robotics)
- Generalist AI, Skild AI, Figure (engineering only), Boston Dynamics, Samsung AI Center, Nokia Bell Labs
- Amazon Robotics / Lab126 (no 2027 PhD intern yet)
- Microsoft Research (only weak matches)
- NVIDIA "2027 Internships: Ph.D. Research Robotics" seen only on aggregators

## 2026-10-26 (weekly run)
16 new openings recorded (6 Meta, 4 NVIDIA, 1 TRI, 4 FieldAI, 1 Dyna Robotics).
Sources: NVIDIA Workday API, Greenhouse/Lever/Ashby APIs, amazon.jobs search, dion-jy.github.io/phd-intern-board feed, web search.
No new relevant postings: Intrinsic (Greenhouse, no interns), Ai2, Amazon, Physical Intelligence, RAI Institute (only engineering interns), Figure (engineering only), Google/DeepMind (general Student Researcher pipeline unchanged), Microsoft Research, Disney Research, Sony AI.
Not recorded (engineering / China-only, lower fit): NVIDIA Shanghai robotics interns (Applied Research Intern Robotics, Humanoid Loco-Manipulation, Robotics Software), FieldAI Sim-to-Real and Mechanical interns.

## 2026-11-02 (weekly run)
23 new openings recorded: Boston Dynamics (1), Meta (6), TRI (5, incl. one duplicate listing), Amazon (1), NVIDIA (3), FieldAI (1), General Motors (2), Palona AI (1), Applied Intuition (3).
Sources: Meta careers sitemap (+ JSON-LD of all 1,300 job pages), NVIDIA / GM / Boston Dynamics / ABB / Disney Workday APIs, Greenhouse/Lever/Ashby APIs, amazon.jobs search, Google careers search, Microsoft careers API, dion-jy.github.io/phd-intern-board.

Manual note (2026-10-27): "Meta positions 1-5 were not posted anymore". These were the 5 Meta rows added 2026-10-26 that returned 404 during the 2026-10-28 archive run. Rechecked via the Meta sitemap and /profile/job_details/ pages (metacareers.com/jobs/<id> now redirects there):
- Still live (archived now): Policy Learning for Robotics (2554989011673624), Multimodal Learning for Robotics (1656954472496223), Robot Foundation Models (27730225806654441).
- Gone, marked `closed`: Dexterous Manipulation and Contact-Rich Control (2053489871986285), Foundational Models for Robotics Research (1078644001656413). They are not in the sitemap and their pages have no JobPosting data.

Archive notes: FieldAI Humanoid Whole Body Learning posting has an empty description in the Lever API, so only the header text was saved. Palona AI (workable.com) is rate-limited by Cloudflare (HTTP 429 / error 1015); the HTML shell was saved and the .md holds a summary of the API description (verbatim text was not obtainable).
No new relevant postings: Intrinsic (Greenhouse, no interns), Ai2, Physical Intelligence, RAI Institute, Dyna, Figure, Disney Research, Sony AI, Google/DeepMind (only new regional Student Researcher pipelines for China, Canada, Israel), Microsoft Research.
Not recorded (lower fit): Waymo 2027 PhD interns (autonomous driving), GM SEAM / Data Scaling Embodied AI, Qualcomm Embodied AI intern (Markham), ABB AI Robotics Intern (Fall 2026), Amazon Robotics SDE/engineering co-ops, NVIDIA Shanghai robotics interns, Dexmate (2025 listing), Bedrock Robotics engineering interns.

## 2026-11-09 (weekly run)
13 new openings recorded: Meta (5: Interactive Physics Simulation for Robotics, Robotic Control Policy, Humanoid Control & Dexterous Manipulation, Robotics Foundation Models Agentic RL, FAIR World Model Foundations [Montreal, missed earlier, weaker match]), TRI (3: World Action Models for Robot Policy, Human-Robot Interaction, Robotics Research Intern Manipulation), NVIDIA (1: Physics Simulation/Newton SWE intern, Zurich), Amazon (1: Robotics Applied Scientist II Intern/Co-op 2027, Taiwan), Samsung Research America (1: Robotics Lab Intern), Intel (1: Robotics PhD Intern), Cambridge Consultants (1: PhD Robotics Engineering Intern, UK, missed earlier).
Sources: Meta careers sitemap (+ JSON-LD of all 1,333 job pages), NVIDIA / Boston Dynamics / GM / Disney / Intel Workday APIs, Greenhouse/Lever/Ashby APIs, amazon.jobs search JSON, Google careers search, Microsoft careers API, dion-jy.github.io/phd-intern-board, web search (Sony AI, Generalist AI, Disney Research).

Manual notes: no new notes since 2026-10-27 (already handled in the 2026-11-02 run).

Closed: 4 Meta rows are no longer in the Meta sitemap and their pages have no JobPosting data — Robotics Foundation Models Mid-Training (1658187582680157), 3D-grounded Generalist Model for Robotics (2267351860492630), Robotics Foundation Models Zurich (1085375117813817), Computational Imaging And Robotics (2857194467985784). Marked `closed`.

Archive notes: Meta pages were fetched from /profile/job_details/<id>/ (the /jobs/<id>/ URL returns HTTP 400 to plain clients); description from JSON-LD. Cambridge Consultants: EU Greenhouse API host is blocked by the network proxy, so the description was extracted from the JSON embedded in the job page. All other postings via public APIs (Lever, Workday cxs, Greenhouse, amazon.jobs). No 404s.
No new relevant postings: Intrinsic (Greenhouse, no interns), Ai2, Physical Intelligence, Dyna, RAI Institute, Applied Intuition, FieldAI, Figure, Boston Dynamics, GM, Disney Research, Sony AI, Generalist AI, Google/DeepMind (only India-region Student Researcher / Research Scientist PhD Intern pipelines), Microsoft Research.
Not recorded (lower fit): TRI Robotics Intern Mechanical Engineering (Cambridge), TRI Accelerated Science / Human Interactive Driving interns, Waymo world-model/simulation PhD interns (autonomous driving), NVIDIA China RL / Cosmos infra interns, Intuitive Surgical / Trace Labs robotics engineering interns.

## 2026-11-16 (weekly run)
14 new rows recorded: Honda Research Institute USA (8: Scaling Multimodal Robot Policy Learning for Dexterous Manipulation, Intelligent Multimodal Representation for Dexterous Manipulation, Physical HRI, Robust Robotic Manipulation, Online Learning for Dexterous Manipulation, High-Fidelity Robotics Simulation and Learning, Heterogeneous Multi-Robot TAMP using LLMs, Disturbance-Resilient Motion Control for Marine Robotics [weaker match]), MERL (3: OR0354 Humanoid Dexterous Manipulation, OR0334 Physical AI for Contact-Rich Humanoid Manipulation, OR0317 VLA Models for Robotic Manipulation), TRI (2: Continual Adaptation for Robotics, Teleoperation and Spatial Computing), Amazon (1: re-post of 2027 Applied Science Internship - Robotics - US under new ID 10604778).
Sources: NVIDIA / Boston Dynamics / GM / Disney / Intel / ABB Workday APIs (via curl; Python urllib now gets a Cloudflare challenge), Greenhouse/Lever/Ashby APIs, Meta careers sitemap (+ JSON-LD of all 1,343 job pages), amazon.jobs search JSON, Google careers search, Microsoft careers API (heavily rate-limited, partial), dion-jy.github.io/phd-intern-board, merl.com internship openings page, usa.honda-ri.com/intern-positions, web search.

Manual notes: no new notes since 2026-10-27. Re-checked the Meta positions from that note: Policy Learning for Robotics, Multimodal Learning for Robotics, Robot Foundation Models are still live in the sitemap; Dexterous Manipulation and Contact-Rich Control and Foundational Models for Robotics Research are still gone. All other `open` Meta rows are still in the sitemap.

Honda RI and MERL had not been rechecked since 2026-10-20. The new Honda rows are all from the new P26INT job-number series. The MERL OR0334 and OR0317 postings may have been up before this run.
Closed: Amazon 10591833 (404, re-posted as 10604778), MERL OR0313 Foundation Models for Humanoid Robots (no longer on the openings page), Honda Memory Representation for Dexterous Manipulation (page 404, not on the intern list).
Re-posts not recorded: Honda P26INT-05/15/16 are second listings of Learning-Based Motion Planning, Policy Learning and Action Grounding, and Test-Time Adaptation, which are already in the CSV.

Archive notes: the MERL clearcompany pages are JS shells, so each .html also holds the matching merl.com openings-page section, and the .md was built from that section. TRI came from the Lever API, Amazon from search.json, and Honda from the page HTML. No 404s on new postings.
No new relevant postings: Meta, NVIDIA (only China-based engineering interns), Intrinsic, Ai2 (only AI for Science / Neuroscience / Open Ecosystem), Physical Intelligence, Dyna, RAI Institute, Applied Intuition, FieldAI, Figure, Skild AI, Boston Dynamics, GM, Disney Research, Sony AI, Generalist AI, Google/DeepMind (only Israel/India Student Researcher pipelines), Microsoft Research.
Not recorded (lower fit): TRI Prototyping and Research Operations intern (undergrad/MS), MERL OR0351 humanoid teleop data collection, MERL SA0336 HRI via multimodal scene understanding, Honda marine-robotics perception/vehicle-dynamics interns, Waymo 2027 PhD interns (autonomous driving), Meta Neural Network Training & HW-SW Co-Design intern, Persona AI humanoid software intern, Intuitive Surgical robotics engineering interns.

## 2026-11-23 (weekly run)
13 new rows recorded:
- TRI (4): Spatial Intelligence for Robotics, Agentic Robotics, Generalist Robot Learning (GRL), World Models / Multimodal Sensing.
- Meta Reality Labs Research (2): Physics-Grounded Multimodal Robot Learning, and Machine Learning for Robotics (edge-ML hardware co-design, a weaker match).
- Amazon (1): Applied Scientist Intern - VLA and DATA, RIVR, Zurich. Posted 2026-11-10 and missed last week.
- MERL (4): OR0362 Robot Learning, CV0357 Physical AI Reasoning, CV0356 Embodied Multi-Agent Cooperation (weaker match), OR0298 Robotic Disassembly (second disassembly listing, may have been up earlier).
- Bosch Research (2): Robot Learning Research Intern, Pittsburgh (BCAI). VLA Research Intern, Sunnyvale (autonomous-driving focus, posted 2026-11-06 and missed earlier).

Sources:
- NVIDIA, Boston Dynamics, GM, Disney, Intel and ABB Workday APIs.
- Lever, Greenhouse and Ashby APIs, including skildai-careers and intrinsicrobotics.
- Meta careers sitemap, plus the JSON-LD of all 1,369 job pages.
- amazon.jobs search.json, Google careers search, Bosch SmartRecruiters API.
- merl.com internship openings and usa.honda-ri.com/intern-positions.
- phd-intern-board.github.io/api/jobs.json. The dion-jy board moved here.
- Web search.
- The Microsoft careers API now returns "Not authorized for PCSX". MSR was checked via the phd-intern-board feed instead, and it had no robotics intern.

Manual notes: no new notes since 2026-10-27. Rechecked the Meta positions from that note:
- Policy Learning for Robotics and Multimodal Learning for Robotics are still live.
- Robot Foundation Models (27730225806654441) is now gone.

Closed (not in the Meta sitemap, and the job_details page has no JobPosting data):
- Meta Robot Foundation Models (27730225806654441)
- Meta Interactive Physics Simulation for Robotics (1143164681833409)
- Meta Humanoid Control & Dexterous Manipulation (1832390484751700)

Archive notes:
- TRI came from the Lever API.
- Meta came from the JSON-LD on the /profile/job_details/ pages, which were already fetched for the sitemap scan.
- Amazon came from search.json, plus the job page HTML.
- MERL .html files hold the clearcompany shell plus the merl.com openings-page section. The .md was built from that section.
- Bosch came from the SmartRecruiters posting API, plus the job page HTML.
- No 404s.

No new relevant postings: NVIDIA (only China-based engineering interns), Intrinsic (no interns on Greenhouse), Ai2 (only Climate Modeling, AI for Science / Neuroscience, Open Ecosystem), Physical Intelligence, Dyna, RAI Institute, Applied Intuition, FieldAI, Figure, Skild AI (only a brand design intern), Boston Dynamics, GM, Disney Research, Sony AI, Generalist AI, Honda RI (no P26INT numbers above 31; the robotics ones are already recorded), Samsung Research America, Google/DeepMind (only a new Tokyo Student Researcher 2027 regional pipeline).

Not recorded (lower fit):
- TRI Robotics Intern, UX Design and Prototyping and Robotics Operations
- Waymo PhD interns, including Depot Automation and Agentic AI (autonomous driving)
- Bosch Agentic AI R&D, Driving Foundations, and the foundation-model interns (healthcare, sensors, time series)
- Amazon Berlin general Applied Scientist PhD pipeline
- Meta AI Agents for Autonomous Laboratories and Computational Mechanics
- NVIDIA Cross-Disciplinary Vision Science
- Flexion Robotics / Mimic (Zurich) intern listings. These were seen only on aggregators, and their ATS was blocked or rate-limited.

## 2026-11-30 (weekly run)
1 new row recorded:
- NVIDIA (1): Software Engineering Intern, Simulation Technology - Summer 2027, Santa Clara (Warp/Newton physics simulation for robotics; BS/MS/PhD, posted 2026-11-25).

Sources:
- NVIDIA, Boston Dynamics, GM, Disney, Intel and ABB Workday APIs (NVIDIA "intern robotics" paginated through all 151 results).
- Lever (tri, field-ai), Greenhouse (intrinsicrobotics, figureai, skildai-careers, agilityrobotics, thealleninstitute) and Ashby (physicalintelligence, generalist, dyna-robotics, 1x) APIs.
- Meta careers sitemap, plus the JSON-LD of all 1,379 job pages.
- amazon.jobs search.json (6 queries), Google careers search, Bosch SmartRecruiters API.
- merl.com internship openings and usa.honda-ri.com/intern-positions.
- phd-intern-board.github.io/api/jobs.json (167 jobs; no new robotics interns, only Waymo AV roles).
- Web search (Disney Research, Sony AI, Ai2, other companies).

Manual notes: no new notes since 2026-10-27. Rechecked the Meta positions from that note: Policy Learning for Robotics and Multimodal Learning for Robotics are still live. All 17 `open` Meta rows are still in the sitemap.

Closed / changed:
- NVIDIA Software Engineering Intern, Physics Simulation (Zurich, JR2029066): Workday API now returns 403 and the job is not in search. Marked `closed`.
- Honda Test-Time Adaptation for Embodied Agents: the original URL returns 404, but the P26INT-16 re-post (URL suffix `-1`) is still listed. URL updated, kept `open`.
- All other open non-Meta rows returned HTTP 200.

Archive notes: the NVIDIA Workday page is a JS shell, so the .html holds the page shell plus the description from the Workday cxs API; the .md was built from the API. No 404s on new postings.

No new relevant postings: Meta (only new: PyTorch On-Device intern), Intrinsic (no interns), TRI (no new robotics interns), Amazon, Google/DeepMind (no new intern pipelines since 2026-11-16), Microsoft Research (board feed: only systems/biology interns), Ai2 (AI for Science / Neuroscience / Climate / Open Ecosystem), Physical Intelligence, Generalist AI, Dyna, Skild AI, Figure (engineering interns only), Agility, 1X, FieldAI, Boston Dynamics (manufacturing/mechanical co-ops), GM, Disney Research, Sony AI (careers page is JS-only; web search found nothing new), MERL (no new robotics numbers), Honda RI (no P26INT numbers above 31), Bosch.

Not recorded (lower fit): NVIDIA Reinforcement Learning Intern (China, autonomous driving), NVIDIA Research Intern World Models and Synthetic Data for Autonomous Driving, GM AI Researcher (AV) Internship PhD (Israel), Waymo 2027 PhD interns (autonomous driving), Mistral AI Physics Models intern (Paris).

## 2026-12-07 (weekly run)
9 new rows recorded:
- Meta Reality Labs Research (2, Redmond, both posted 2026-12-03): Agentic Robot Policy, and Robotics Sim-to-Real Learning.
- TRI (2): Robotics Intern, Tactile Sensing (Cambridge). Robotics Intern, Mobile Manipulation (Los Altos). Mobile Manipulation is a software/reliability role and a weaker match.
- MERL (2): OR0363 Human-Guided Robot Learning and Collaborative Interactions, and OR0364 VLA Policies for Real-World Robotic Manipulation.
- Bosch Research (1): PhD Industrial Sabbatical on Embodiment-Aware Transfer of Human Skills to Robots, Renningen, DE. This is a PhD research internship starting Feb 2027. The German-language duplicate (744000163821279) was not recorded.
- Microsoft Research (2): Research Intern, AI for Digital Fabrication (Redmond, posted 2026-12-03, weaker match). MSR Asia Tokyo Research Sciences Intern (Embodied AI / Robotics). The Tokyo role was posted ~2026-08 and missed earlier because the MS careers API was unavailable.

Sources:
- Lever (tri, field-ai), Greenhouse (intrinsicrobotics, figureai, skildai-careers, agilityrobotics, thealleninstitute, roboforce, locusrobotics) and Ashby (physicalintelligence, generalist, dyna-robotics, 1x) APIs.
- NVIDIA Workday API ("intern robotics", all 152 results).
- Meta careers sitemap, plus the JSON-LD of all 1,449 job pages.
- amazon.jobs search.json (9 queries), Google careers search (33 intern listings, none mention robotics), Microsoft careers pcsx API (works again), Bosch SmartRecruiters API.
- merl.com internship openings, usa.honda-ri.com/intern-positions.
- phd-intern-board.github.io/api/jobs.json (190 jobs).
- Web search (Sony AI, Disney Research, general).

Not checked: the Boston Dynamics, GM, Disney, Intel and ABB Workday APIs, and the NVIDIA "research intern" query. Workday returned HTTP 429 (rate limit) on every try during this run.

Manual notes: no new notes since 2026-10-27. Rechecked the Meta positions from that note:
- Policy Learning for Robotics (2554989011673624) is now gone. It is not in the sitemap and its page has no JobPosting data. Marked `closed`.
- Multimodal Learning for Robotics (1656954472496223) is still live.

Closed:
- Meta Policy Learning for Robotics (2554989011673624)
- Meta FAIR World Model Foundations (1406585275871250)
Neither is in the sitemap, and neither page has JobPosting data.

All other open non-Meta, non-Workday rows returned HTTP 200.

Archive notes:
- TRI came from the Lever API.
- Meta came from the JSON-LD on the /profile/job_details/ pages.
- MERL .html files hold the clearcompany shell plus the merl.com openings-page section. The .md was built from that section.
- Bosch came from the SmartRecruiters posting API.
- Microsoft came from the pcsx position_details API plus the job page HTML.
- No 404s.

No new relevant postings: Intrinsic (no interns), Ai2 (only Robotics [already recorded], AI for Science / Neuroscience / Climate / Open Ecosystem), Physical Intelligence, Generalist AI, Dyna, Skild AI, Figure (engineering interns only), Agility, 1X, FieldAI, Amazon, Google/DeepMind, NVIDIA (only China/AV/hardware interns), Honda RI (no P26INT numbers above 31), Sony AI, Disney Research.

Not recorded (lower fit):
- TRI Robotics Intern, Research Transfer and Operations (robot log/tooling infrastructure)
- TRI Seedling Foundry Human-Scale Mobility
- TRI Automated Driving Pre-training and Interpretability
- Bosch AI Research Intern, Pittsburgh (data curation/auto-labeling; embodied AI listed as one area)
- Amazon SLAM / Computer Vision Intern, RIVR Zurich (BSc-level SDE)
- Amazon Robotics System Admin Engineer Intern
- NVIDIA Hardware Applications Engineering Intern, Physical AI
- RoboForce ML Engineer Intern, AI & Robotics
- Wayve Spatial AI / MEGA / FORGE interns (driving)
- Waymo PhD interns (driving)
- Meta AI Agents for Autonomous Laboratories
- Physical Intelligence Mechatronics Intern

## 2026-12-14 (weekly run)
3 new rows recorded:
- NVIDIA (1): Research Intern, Robotics - 2027, Singapore (JR2031197, posted 2026-12-09). NVIDIA Research, agentic robotics, PhD.
- MERL (1): OR0374 Robotic Manipulation and Control of Deformable Objects (Cambridge, MA). PhD, immediate start, flexible duration.
- Meta Reality Labs Research (1): Soft Materials for Robotic Skins and Wearables (Redmond, posted 2026-12-08). Weaker match: materials-science focus.

Sources:
- Lever (tri, field-ai, rai), Greenhouse (intrinsicrobotics, figureai, skildai-careers, agilityrobotics, thealleninstitute, roboforce, locusrobotics, apptronik) and Ashby (physicalintelligence, generalist, dyna-robotics, 1x, applied) APIs.
- NVIDIA Workday API ("intern robotics": pages at offsets 0, 40, 80 and 100 of 152 results; the other pages stayed rate-limited with HTTP 429).
- Meta careers sitemap, plus the JSON-LD of all 1,470 job pages.
- amazon.jobs search.json (9 queries), Google careers intern listings (first 3 pages, 50 listings, none robotics-specific), Microsoft careers pcsx API ("robotics intern", after several 429 retries), Bosch SmartRecruiters API.
- merl.com internship openings, usa.honda-ri.com/intern-positions.
- phd-intern-board.github.io/api/jobs.json (178 jobs).
- Web search (Sony AI, Disney Research, Intrinsic, general).

Not checked: the Boston Dynamics, GM, Disney, Intel and ABB Workday APIs. Workday returned HTTP 429 (rate limit) again.

Manual notes: no new notes since 2026-10-27. Rechecked the Meta positions from that note: Multimodal Learning for Robotics (1656954472496223) is still live. All other `open` Meta rows except Sim-to-Real are still in the sitemap.

Closed:
- Meta Robotics Sim-to-Real Learning (2080894872740181): not in the sitemap, page has no JobPosting data.
- TRI Robotics Intern, Human-Robot Interaction (11da7518): gone from the Lever board, API returns 404.
- MERL OR0317 VLA Models for Robotic Manipulation and OR0362 Robot Learning: no longer on the MERL openings page.
- Applied Intuition Research Intern x3 (World-Action Foundation Model, Reinforcement Learning, Robotic Hardware/Simulation/Data): job pages 404, and the Ashby board lists no intern roles at all.
RAI Institute "Internship (Research team)" is still live; Lever now titles it just "Internship".

Archive notes:
- NVIDIA: the Workday page is a JS shell, so the .html holds the page shell plus the description from the Workday cxs API; the .md was built from the API.
- Meta came from the JSON-LD on the /profile/job_details/ page.
- MERL: the .html holds the clearcompany shell plus the merl.com openings-page section. The .md was built from that section.
- No 404s on new postings.

No new relevant postings: TRI (newest intern is HCAI HCI, not robotics), Intrinsic (no interns), Ai2 (only Robotics [already recorded], AI for Science, Climate, Open Ecosystem), Physical Intelligence, Generalist AI, Dyna, Skild AI, Figure (engineering interns only), Agility, Apptronik, 1X, FieldAI, Amazon, Google/DeepMind, Microsoft Research, Honda RI (no P26INT numbers above 31), Bosch, Sony AI, Disney Research.

Not recorded (lower fit):
- Meta Actuation Materials & Devices (materials/MEMS actuators)
- Meta Exocentric-to-Egocentric Video Generation
- MERL CI0371 Neuromorphic Computing
- NVIDIA DLA / PVA Arch interns (Shanghai), Applied Research Intern (Yerevan)
- Amazon Robotics System Admin Engineer Intern
