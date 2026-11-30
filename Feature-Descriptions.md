# Feature Descriptions

CareerConnect provides distinct workflows tailored to **Job Seekers** and **Recruiters**, supported by automated notifications and Generative AI resume analysis.

## 1. Authenticated & Role-Based Profile

- *Account Registration & Login:** Users register as either a **Job Seeker** or a **Recruiter**. Credentials are hashed with `bcrypt`, and sessions are authenticated via JSON Web Tokens (JWT).
- **Profile Management:**
  * *Job Seekers* can update their bio, skills, and work experience.
  * *Recruiters* can create new job postings, manage their job postings, and invite new recruiters to join their company page.

## 2. Resume Upload & Management *(Job Seeker)*
- **Multi-Resume Support:** Job seekers can upload, download, replace, and delete resumes directly from their profile dashboard.
- **Application Pairing:** When applying to a job posting, users select which stored resume version to attach—ensuring an accurate historical record of which document was sent to each employer.

## 3. Job Posting Management *(Recruiter)*
- **Full CRUD Operations:** Recruiters can create new job listings (specifying title, company, location, job type, description, and application deadline (optional)), edit existing postings, or close/remove filled roles.
- **Applicant Review:** Recruiters can view all candidates who applied to a given posting, inspect their profiles and attached resumes, and update their hiring status.

## 4. Job Search, Filtering & Saved Jobs *(Job Seeker)*
- **Search & Filter:** Job seekers can query open positions by keywords and filter results by location and employment type (e.g., Full-Time, Part-Time, Internship, Remote).
- **Saved Jobs / Bookmarks:** Users can bookmark postings of interest to build a shortlist and apply at a later time.

## 5. Application Submission & Status Tracking
- **One-Click Application:** Job seekers apply directly to listings using their profile and chosen resume.
- **Application History Dashboard:** Displays all submitted applications in a unified tracker:
  - `Total Applications` — Application submitted and awaiting recruiter review.
  - `Under Review` — Application is being reviewed by a recruiter.
  - `Interview` — Candidate selected for interview stages.
  - `Offers` — Job offer extended to the candidate.

## 6. Notifications & Deadline Reminders
- **Deadline Alerts:** Automated reminders notify job seekers when saved jobs or in-progress applications are approaching their submission deadlines.
- **Status Updates:** Users receive notifications when a recruiter updates the status of one of their submitted applications.

## 7. Generative AI Feature: AI Resume Review
- **Automated Resume Analysis:** Job seekers can run an AI-powered review on their uploaded resumes before applying to a job.
- **Actionable Feedback:** The Generative AI module parses the resume content and job information and returns structured recommendations covering:
  - **Formatting & Clarity:** Readability, section organization, and bullet-point impact.
  - **Content & Skill Gaps:** Missing technical or soft skills relative to target roles.
  - **Strong Suites & Job Compatibility**: Where the candidate is doing well and how good of a match the job is for them.

## 8. Additional Original Feature: More detailed profile page
- **Skill List**: Applicants can curate their profile by adding a set of skills that are easily viewable by recruiters, allowing them to parse their information faster.
- **Employment History**: Applicants can also add their employment history to their profile, once again allowing recruiters to access this information faster.
- **AI Automated Parsing**: When uploading a resume to their profile page, a job seeker can have an AI automatically extract relevant information which can then automatically populate their profile (skills and employment history).