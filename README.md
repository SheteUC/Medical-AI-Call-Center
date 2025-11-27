# Final Design Report: Medical AI Call Center Platform

## Table of Contents

1.  Team Names and Project Abstract
2.  Project Description
3.  User Stories and Design Diagrams
4.  Project Tasks and Timeline
5.  ABET Concerns Essay
6.  PPT Slideshow
7.  Self-Assessment Essays
8.  Professional Biographies
9.  Budget
10. Appendix
-----

## Team Names and Project Abstract

**Team Member:**

  * **Atharv Shete** (Solo Developer)

**Advisors:**

  * **Basil Bakri** (External Industry Advisor, Orient Innovations)

**Project Abstract:**
This project involves designing and implementing a HIPAA-compliant communication platform for medical practices. The system leverages the Twilio API suite and AI models (OpenAI Whisper and GPT) to intelligently triage inbound patient calls, automate routing and scheduling, and provide post-call analytics like summarization and sentiment analysis to improve office efficiency.

-----

## Project Description

*Ref: Assignment \#2*

The **Medical AI Call Center Platform** is a sophisticated system designed to modernize how medical practices handle patient communications. The core objective is to use Artificial Intelligence to automatically manage and triage inbound patient calls by distinguishing between urgent, non-urgent, and complex inquiries.

**Key Features:**

  * **Intelligent Triage:** Uses OpenAI Whisper for transcription and GPT for intent recognition to classify call urgency.
  * **Automation:** Automates tasks such as routing to urgent care or operators, appointment scheduling, and sending reminders.
  * **Analytics:** Provides detailed post-call analytics, including summarization and sentiment analysis.
  * **Compliance:** strictly adheres to HIPAA security and compliance standards, including secure data logging to a cloud-based backend.
  * **Technologies:** Twilio (Programmable Voice, Messaging, Flex), OpenAI API, AWS/Azure, and PostgreSQL.

-----

## User Stories and Design Diagrams

*Ref: Assignment \#4*

### User Stories

1.  **As a patient**, I want to call my doctor's office and have my request understood immediately by an AI, so that I can be routed to the right person or get help without a long wait time.
2.  **As an on-call provider**, I want to receive automated, secure alerts only for truly urgent patient issues, so that I can reduce alert fatigue and respond immediately to critical emergencies.
3.  **As a call center operator**, I want to receive escalated calls that the AI cannot handle, along with a real-time transcript and summary of the issue, so that I can resolve the patient's complex needs efficiently without asking them to repeat themselves.
4.  **As an office administrator**, I want the system to automatically handle common tasks like appointment scheduling and reminders, so that I can focus on more complex administrative duties and in-person patient care.
5.  **As a compliance officer**, I want to ensure all patient communications are logged in a HIPAA-compliant manner, so that the practice remains secure and avoids legal penalties.

### Design Diagrams

*(Note: Please insert the actual images from your `Design Diagrams.pdf` here. Below are the descriptions based on your file.)*

**Level 0: High-Level System View (Black Box)**

  * **Purpose:** Illustrates the system's primary inputs and outputs as a single unit.
  * **Inputs:** Patient Inbound Call (Voice), Inbound Message (SMS/Chat).
  * **Outputs:** Secure Alert to On-Call Provider, Escalated Call + Context to Live Operator, Automated Response to Patient, Call Log & Summary to EHR/CRM System.

**Level 1: Subsystem Elaboration**

  * **Purpose:** Breaks the system down into major internal subsystems showing data flow.
  * **Flow:**
    1.  **Patient** input flows into the **Twilio Communication Layer** (handling Voice/SMS).
    2.  Twilio sends a webhook to the **AI Triage Core (Backend)**.
    3.  The Core uses **Twilio Media Streams** to capture audio.
    4.  The Core interacts with external actors (Provider, Operator, EHR).

**Level 2: Detailed Component View**

  * **Purpose:** detailed view of the backend logic and external API integrations.
  * **Components:**
      * **Twilio Communication Layer:** Handles inbound voice/SMS.
      * **AI Triage Core (Backend):** Manages logic, Webhooks, and Media Streams.
      * **External AI Services:** OpenAI Whisper API (transcription) and OpenAI GPT API (intent recognition).
      * **Secure Database:** (PostgreSQL) Logs PHI and transcripts.
      * **External APIs:** Scheduling and response systems.

-----

## Project Tasks and Timeline

*Ref: Assignments \#5-6*

### Task List

1.  **Investigate** and finalize Twilio BAA for HIPAA eligibility.
2.  **Specify** secure cloud backend architecture (AWS/Azure) and encryption policies.
3.  **Design** secure PostgreSQL database schema for PHI and metadata.
4.  **Develop** initial backend webhook for Twilio Programmable Voice.
5.  **Implement** Twilio Media Streams for live audio capture.
6.  **Integrate** OpenAI Whisper API for real-time transcription.
7.  **Design** prompt engineering for GPT intent recognition (urgent vs. non-urgent).
8.  **Develop** secure routing module for provider alerts.
9.  **Implement** Twilio Messaging workflow for follow-ups/reminders.
10. **Configure** Twilio Flex Agent Desktop for escalated calls.
11. **Obtain** and integrate third-party scheduling API (e.g., Acuity).
12. **Develop** post-call processing module for AI summaries.
13. **Implement** CRM/EHR sync features.
14. **Test** end-to-end call flow and validation.
15. **Document** API endpoints and HIPAA compliance strategy.
16. **Refine** sentiment analysis pipeline.

### Timeline & Effort Matrix

  * **Timeline:** Weekly self-reviews on Fridays; Bi-weekly advisor meetings on Wednesdays.
  * **Effort Matrix:**
      * **Atharv Shete:** 100% Responsibility for all tasks (Project Management, Architecture, Compliance, Backend/Frontend Dev, AI Integration, Testing, Documentation).

-----

## ABET Concerns Essay

*Ref: Assignment \#7*
Link: https://mailuc-my.sharepoint.com/:b:/g/personal/sheteaa_mail_uc_edu/EX9CbaFctlBIqoLLkk69YE4BMFGKjoviAVKyqAAGn7IwjA?e=dZtUdT

-----

## PPT Slideshow

*Ref: Assignment \#8*
Link: https://mailuc-my.sharepoint.com/:x:/g/personal/zhao3y3_ucmail_uc_edu/ER-6wJNNhOlBnhW53D3SDJwBKEEfCzhjzBmh53FnwNpJpw?e=7yjuuB

-----

## Self-Assessment Essays

*Ref: Assignment \#3*
Link: https://mailuc-my.sharepoint.com/:b:/g/personal/sheteaa_mail_uc_edu/EW_5Tl3S0LNJsGwEfM2cSqsB-om93iCDsRzW4UnX6YEByw?e=7Q0kT0

-----

## Professional Biographies

*Ref: Assignment \#1*

**Atharv Shete**

  * **Role:** Fifth Year | B.S. in Computer Science, University of Cincinnati (CEAS)
  * **Experience:**
      * **Senior Venture Analyst** @ Center for Entrepreneurship
      * **Front-end Web Developer Co-op** @ Digital Scholarship Center
      * **Controls Engineering Co-op** @ TREW
  * **Contact:** sheteaa@mail.uc.edu | +15139138031.

-----

## Budget

  * **Expenses to Date:** $0.00 (No specific expenses listed in provided contracts).
  * **Donations:** N/A
  * **Note:** Project leverages student licenses or free tiers for initial development where applicable (e.g., Twilio trial, AWS free tier) as implied by the academic nature of the project.

-----

## Appendix

  * **Evidence of Effort:**
      * **Advisor Meetings:** Bi-weekly meetings with Dr. Bakri (Wednesdays).
      * **Industry Collaboration:** Interaction with Basil Bakri (Orient Innovations) including NDA execution.
      * **Work Hours:** Weekly Friday self-review sessions to ensure timeline adherence.
  * **References:**
      * Twilio API Documentation
      * OpenAI API Documentation
      * HIPAA Compliance Guidelines
