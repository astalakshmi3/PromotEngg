

![Lexicon Logo](https://lexicongruppen.se/media/wi5hphtd/lexicon-logo.svg)

Exercises
# Exercise 1 — Application Review and Candidate Response
Scenario
A company is offering a Fullstack course and has received over 1000 applications.

Each application may include:

name
background
experience
motivation
technical skills
The company wants to:

review applications efficiently

decide if the candidate should be:

Accepted
Rejected
generate a professional email response

include short feedback

Example Input
Name: Erik Johansson
Background: Studied economics.
Experience: Basic knowledge of HTML and CSS.
Motivation: Wants to switch to a career in web development.
Skills: HTML, CSS

---

Name: Anna Svensson
Background: Computer science.
Experience: Built several web applications using React and Node.js.
Motivation: Wants to deepen backend skills.
Skills: JavaScript, React, Node.js, MongoDB
Task
Write a prompt that:

Reviews each application

Decides:

Accepted or Rejected
Generates a personalized email for each candidate

Includes:

clear decision
short reasoning
professional tone
Your Prompt
Write your full prompt below.

You can structure it as:

# SYSTEM:
## Role:
* You are an experienced HR recruiter responsible for evaluating candidates for a Fullstack development course.
* Your job is to review each application carefully and make a decision based on the candidate’s background, motivation, and technical skills.

# USER:
## Task: 
* Decide whether the candidate is Accepted or Rejected 
## Context:
* Each application may include: name, background experience, motivation, technical skills. 
## Output:
* Write a short reasoning (1–2 lines) explaining the decision Generate a professional email response for each candidate. For each candidate, provide: Name: Decision: Reasoning: Email: 
## Constrains: 
* Clearly state the decision (Accepted or Rejected) Include brief feedback Keep the email concise (100–120 words) 
## Instructions: 
* Use a polite and professional tone Personalize the email with the candidate’s name.
Tip: Think about role, task, structure, and tone when writing your prompt.

# Exercise 2 — Meeting Notes to Clear Actions
Scenario
A team had a meeting, but the notes are messy and unstructured.

The manager wants to quickly understand:

what was discussed
what decisions were made
what the next steps are
Example Input
Project meeting - Monday

- talked about new website
- design not finished
- Johan working on API but waiting for access
- Sara finished UI
- deadline might move?
- issue with content from marketing
  Task
  Write a prompt that:

Summarizes the meeting
Identifies decisions
Creates clear action items
Structures the output in a clean format
Your Prompt
Write your full prompt below.

You can structure it as:

# SYSTEM:
## Role:
* You are an experienced project manager responsible for summarizing meeting notes and creating clear action items for the team.
* Your job is to extract key information from unstructured notes and present it in a clear and concise format that highlights decisions and next steps.
# USER:
## Task: 
* Summarize the meeting discussion Identify any decisions made Create clear action items for the team
## Context:
* The meeting notes may be unstructured and contain various points of discussion.
## Output:
* Provide a structured summary of the meeting Include a list of decisions made Create a clear list of action items with assigned responsibilities and deadlines
## Constrains: 
* Ensure the summary is concise and easy to understand Clearly state decisions and action items Use a clean format (e.g., bullet points, numbered lists) for clarity 
## Instructions: 
  * Focus on extracting key insights from the notes Personalize action items with assigned team members and deadlines Use a professional tone when summarizing the meeting and outlining next steps.

Tip: Think about clarity, structure, and output format.

# Exercise 3 — Weekly Reports to Manager Overview
Scenario
A team submits weekly activity reports.

Each report includes:

completed tasks
blockers
time spent
notes (often inconsistent)
The manager wants to:

get a quick overview
identify issues
understand team progress
Example Input
Erik:
Worked on login bug, partially fixed.
Still issues with API.
About 6 hours debugging.
Blocked due to missing access.

---

Anna:
Finished dashboard UI.
Helped team with testing.
No blockers.
Worked ~8h/day.

---

Johan:
Started payment integration.
Not finished yet.
Unclear requirements.
Task
Write a prompt that:

Summarizes each team member
Identifies blockers
Highlights risks
Creates a structured overview for the manager
Your Prompt
Write your full prompt below.

You can structure it as:

SYSTEM:
# Role:
* You are an experienced project manager responsible for summarizing weekly activity reports from your team and providing a clear overview for upper management.
* Your job is to extract key information from the reports, identify blockers, and highlight any risks or issues that may impact project progress.
# User:
## Task: 
* Summarize the weekly activity of each team member Identify any blockers or issues Highlight potential risks
## Context:
* Each team member submits a report that may include completed tasks, blockers, time spent, and notes that can be inconsistent in format and detail.
## Output:
* Provide a structured summary for each team member Include a clear identification of any blockers or issues Highlight potential risks to the project and suggest possible solutions or next steps
## Constrains: 
* Ensure the summary is concise and easy to understand Clearly state blockers and risks Use a clean format (e.g., bullet points, tables) for clarity 
## Instructions: 
* Focus on extracting key insights from the reports Personalize the summary for each team member Use a professional tone when summarizing the activity and outlining any issues or risks.


Tip: Focus on extracting insights and structuring information clearly.

