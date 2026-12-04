# EmmanuelPosholi-Portfolio-WIL-

Student: Emmanuel Posholi 
---
Student Number: 222144408
---
Assessment: Project Presentation 3 Github Portfolio
---
# YES Platform – Youth Employment Service

## Work Integrated Learning Portfolio

---

# Project Overview

As part of my Work Integrated Learning placement, I helped to develop the **YES Platform (Youth Employment Service)**, a mobile employment and work experience platform that seeks to link South African youth to employment and host enterprises.

The website offers different experiences for youth candidates and host enterprises. Youth can build profiles, add skills and career interests, look for opportunities, view company profiles, submit weekly activity logs and create a record of verified skills and work experience.

The host companies can register company profiles, design work opportunities, view recommended candidates, check the skill profile of applicants, assign, and give feedback.

The platform also employs a multi-signal matching system that takes into account a range of factors including skills, geographical location, and career aspirations, to suggest appropriate matches and opportunities.

> **Note on the STAR method:** Each section of this portfolio is presented using the STAR method – **S**ituation, **T**ask, **A**ction and **R**esult – to show clearly what the context was, what was required of me, what I did, and what the outcome was.

## My Role

I contributed to the project from both a **Full-Stack Development** and **Quality Assurance (QA)** perspective.

My responsibilities included:

- Frontend development and testing
- Backend API integration
- Testing application functionality
- Identifying and reporting bugs
- Validating user workflows
- Testing frontend and backend integration
- Reviewing functionality from the user's perspective
- Contributing to improvements and fixes

## Technologies Used

- React Native
- Expo
- TypeScript
- Python
- Flask
- SQLite
- NumPy
- REST APIs
- Git
- GitHub

---

# 1. Agile Team Charter

## Evidence

#### Situation

Our team was building the YES Platform, a mobile application meant to strengthen the link between South African youth and meaningful work experiences, while giving host businesses the capabilities to manage opportunities, candidates and workplace development. With several people working on different parts of the application, we needed an Agile Development methodology to organise our work, report on progress and keep everyone working towards the same goals.

#### Task

My task, together with the team, was to agree on clear objectives and working agreements that would guide the project. As both a Full-Stack Developer and a QA engineer, I was also responsible for making sure that testing was built into the way we worked from the start.

#### Action

Together, we set the following team objectives:

#### Team Objectives

- Build a functional application for youth and host enterprises.
- Provide separate experiences for youth and host users.
- Allow youth to create and maintain skills profiles.
- Allow host enterprises to create and manage opportunities.
- Develop a matching system based on multiple factors.
- Allow hosts to review and assign candidates.
- Track candidate work experience and development.
- Test functionality throughout development.
- Identify and resolve defects.

We then agreed on the following working agreements:

#### Working Agreements

- Communicate development progress regularly.
- Break larger features into smaller manageable tasks.
- Use Git and GitHub for source code management.
- Test functionality before considering work complete.
- Communicate blockers and technical issues.
- Review completed functionality against requirements.
- Test complete workflows after integration.

#### Result

The team had a shared plan and set of rules that guided the project from start to finish. The following evidence shows the planning and working agreements used by the team during the project.

## Team Charter Evidence

### Team Charter / Planning Screenshot

> <img width="859" height="527" alt="project charter" src="https://github.com/user-attachments/assets/089b6bc4-2497-4c34-9746-fb9f847eaf4e" />


<img width="859" height="527" alt="project charter2" src="https://github.com/user-attachments/assets/e57d8c22-19a7-409f-bec4-58d021f83f37" />

<img width="837" height="517" alt="project charter3" src="https://github.com/user-attachments/assets/2788dfb8-d393-47ce-b57d-1e3839ef976d" />


## Reflection

#### Situation

Working within an Agile team showed me that software development involves much more than writing code.

#### Task

Because I worked as both a Full-Stack Developer and a QA engineer, I had to make sure that each feature was technically functional and also user-friendly.

#### Action

I communicated regularly with the team about progress and problems, and I raised issues early whenever I found them in the front end, back end API or database.

#### Result

I learned that communication between development and testing is essential, and that a small flaw in one part of the system can have a significant impact on a user's workflow. Working in the team helped me expand my knowledge of communication, accountability, collaboration and software development in an Agile environment.

---

# 2. User Stories and Tasks

## Evidence

#### Situation

The YES Platform had two main types of users with different needs:

1. Youth candidates
2. Host enterprises / SMEs

The team needed a way to describe features from the perspective of these users so that development stayed focused on what they actually wanted to achieve.

#### Task

My task was to understand and work from user stories, and to break them down into development tasks that I could implement and later test against the expected behaviour.

#### Action

User stories were written to describe the features from the perspective of the users. Examples include:

| ID | User Story | Priority |
|---|---|---|
| US01 | As a youth user, I want to register my skills and career interests so that I can receive relevant work opportunities. | High |
| US02 | As a youth user, I want to view recommended opportunities so that I can find work suited to my profile. | High |
| US03 | As a youth user, I want to submit weekly activity logs so that my work experience can be recorded. | High |
| US04 | As a host enterprise, I want to register my company so that I can participate as a host on the platform. | High |
| US05 | As a host enterprise, I want to create work opportunities so that suitable youth can be identified. | High |
| US06 | As a host enterprise, I want to review candidate profiles so that I can make an informed placement decision. | High |
| US07 | As a host enterprise, I want the system to recommend suitable candidates so that I can identify candidates efficiently. | High |
| US08 | As a host enterprise, I want to assign a candidate manually so that I remain responsible for the final placement decision. | High |
| US09 | As a host enterprise, I want to provide feedback so that candidate performance can be recorded. | Medium |
| US10 | As a user with unreliable connectivity, I want my actions to synchronise when connectivity returns so that my work is not lost. | Medium |


## Example User Story Breakdown

### Candidate Matching

**User Story:**

> As a host enterprise, I want the system to recommend suitable candidates so that I can identify candidates efficiently.

**Development Tasks:**

- Retrieve registered youth profiles.
- Retrieve task requirements.
- Compare candidate skills with required skills.
- Consider geographical proximity.
- Consider career goal alignment.
- Calculate candidate matching scores.
- Rank candidates.
- Generate matching reasons.
- Return results through the API.
- Display ranked candidates.
- Test candidate ranking.

#### Result

Breaking the candidate matching story into these tasks made a large feature manageable and gave me clear expected behaviour to test against.

## Reflection

#### Situation

Requirements for the platform were written as user stories rather than technical instructions.

#### Task

I needed to translate these stories into development work and later check the finished functionality against them.

#### Action

Instead of immediately thinking about technical implementation, I first considered what the user wanted to achieve, and then broke each story into smaller tasks.

#### Result

I discovered that candidate matching, which appears to the user as one feature, depends on several components, including profile information, task requirements, API communication, matching calculations and the user interface. From a QA perspective, user stories also gave me clear expected behaviour that could be compared against the completed functionality.

---

# 3. Product Backlog

## Evidence

#### Situation

The YES Platform required a large amount of functionality, improvements and technical work. Not all of it could be done at once, and some features depended on others.

#### Task

The team needed to list all the required work in one place and prioritise it according to its importance to the main application workflows.

#### Action

We created a Product Backlog and prioritised the items:

| ID | Backlog Item | Type | Priority | Status |
|---|---|---|---|---|
| PB01 | Youth onboarding | Feature | High | Done |
| PB02 | Host onboarding | Feature | High | Done |
| PB03 | Youth profile management | Feature | High | Done |
| PB04 | Host company profiles | Feature | Medium | Done |
| PB05 | Multi-signal candidate matching | Feature | High | Done |
| PB06 | Host task creation | Feature | High | Done |
| PB07 | Task lifecycle management | Feature | High | Done |
| PB08 | Candidate profile inspection | Feature | High | Done |
| PB09 | Candidate assignment | Feature | High | Done |
| PB10 | Weekly activity logs | Feature | Medium | Done |
| PB11 | Micro-credential verification | Feature | Medium | Done |
| PB12 | Host feedback and ratings | Feature | Medium | Done |
| PB13 | Offline action synchronisation | Feature | Medium | Done |
| PB14 | Partner routing | Feature | Medium | Done |
| PB15 | API connection configuration | Technical | Medium | Done |

#### Result

All fifteen backlog items were completed. Core functionality such as youth onboarding, host onboarding, task creation, candidate matching and candidate assignment was given higher priority because other functionality depended on it.

## Reflection

#### Situation

The project contained many features of different levels of importance.

#### Task

I needed to understand how the team decided what to work on first.

#### Action

I followed the priorities set in the Product Backlog and paid attention to which features other features relied on.

#### Result

I learned that a Product Backlog is not simply a list of features. It provides a structured view of the work required and helps the team determine which functionality should be addressed first.

---

# 4. Sprint Backlog

## Evidence

#### Situation

While the Product Backlog represented the overall work required for the application, the team could not develop everything at once. Work had to be selected for particular sprints.

#### Task

My task was to complete the sprint work assigned to me, including both development and QA tasks, for a sprint focusing on candidate matching and assignment.

#### Action

For this sprint, the Sprint Backlog contained the following tasks:

| Task | Related Story | Status |
|---|---|---|
| Retrieve youth candidates | Candidate Matching | Done |
| Implement skill matching | Candidate Matching | Done |
| Implement location consideration | Candidate Matching | Done |
| Calculate candidate score | Candidate Matching | Done |
| Rank candidates | Candidate Matching | Done |
| Display matching reasons | Candidate Matching | Done |
| Create candidate inspection screen | Candidate Review | Done |
| Implement assignment endpoint | Candidate Assignment | Done |
| Save candidate assignments | Candidate Assignment | Done |
| Test candidate matching | QA | Done |
| Test assignment workflow | QA | Done |

#### Result

All sprint tasks were completed, and functionality was tested as it was finished rather than waiting until the entire application was complete.

## Reflection

#### Situation

Developing the entire application at once would have made it difficult to track progress and identify problems.

#### Task

I needed to work within smaller goals and understand how the pieces of work related to each other.

#### Action

I worked through the sprint tasks in order and tested each part as it was completed.

#### Result

I learned why Agile development uses sprints. Dividing work into smaller goals made development more manageable. I also learned that features depend on previous work: candidate matching depends on youth profiles and host opportunities being available, and candidate assignment depends on the matching and candidate profile functionality.

---

# 5. Agile Logbook

## Evidence

#### Situation

Throughout the project, development activities, progress, challenges, testing activities and lessons learned needed to be recorded so that the team and I could track how the application changed.

#### Task

My task was to keep an Agile Logbook and take part in stand-up reporting to document my work honestly and regularly.

#### Action

I recorded my work in a Google Sheets logbook and provided stand-up reports during the project.

## Agile Logbook Evidence

### Google Sheets Logbook

<img width="1006" height="768" alt="google sheets" src="https://github.com/user-attachments/assets/077d2a18-1b6f-40af-896b-7eda6f5fbeca" />


<img width="1357" height="521" alt="google sheets1" src="https://github.com/user-attachments/assets/9ed7d402-cc51-416f-ae75-a41e5273ae56" />



### Stand-Up Evidence

<img width="1063" height="551" alt="standup report" src="https://github.com/user-attachments/assets/9fd24ed1-db23-47c0-8ba5-a7ad1f558e08" />

<img width="1119" height="485" alt="standup report 1png" src="https://github.com/user-attachments/assets/35836f26-7b50-43f3-9775-e9a25789d1cc" />

#### Result

The logbook gave a clear record of the work, challenges and lessons from the project. Two example entries are shown below in STAR format.

## Example Logbook Entry

### Development Activity – Candidate Matching

#### Situation

I was working on the candidate matching functionality. Candidate suitability could not be determined accurately using only one factor.

#### Task

I needed to make the system rank candidates in a way that was accurate and useful to host enterprises.

#### Action

Multiple signals were considered when calculating candidate rankings, including skills, location and career goals. Reasons were also provided to explain each recommendation.

#### Result

The rankings became more useful because several pieces of information were considered. I learned that users should be able to understand why the system has made a recommendation.

---

## Example Logbook Entry – Quality Assurance

#### Situation

I tested different parts of the application and reviewed complete user workflows. Some problems only became visible when multiple parts of the system were connected.

#### Task

I needed to make sure the application worked correctly, not only as separate features but as a whole.

#### Action

Complete workflows were tested in addition to individual features. Testing included:

- User registration
- Profile updates
- API communication
- Task creation
- Candidate matching
- Candidate assignment
- Weekly logs
- Host feedback
- Navigation
- Data persistence

#### Result

I learned that testing individual components is important, but it is not enough. Integration testing is necessary because some defects only become visible when the frontend, backend and database interact.

---

## Agile Logbook Reflection

#### Situation

Software development in this project was iterative. Features were planned, developed, tested and improved based on the results of testing and feedback.

#### Task

I needed to reflect on how the application changed and how my own approach should change with it.

#### Action

I kept a record of my development activities and worked from both a Full-Stack Development and QA perspective. I started asking questions such as:

- What happens if the user enters incorrect information?
- What happens if the API is unavailable?
- What happens if no candidates match?
- What happens if data is missing?
- Can a user move a task into an invalid state?
- Is information being saved correctly?
- Does the complete workflow work?

#### Result

This changed the way I approached development and testing, and gave me a better understanding of the iterative software development process.

---

# 6. Application Evidence

#### Situation

The YES Platform needed to be shown as a working application, not only described.

#### Task

I needed to provide proof of the platform that was developed.

#### Action

I captured screenshots of key parts of the application.

#### Result

This section demonstrates the actual YES Platform that was developed.

## Role Selection

<img width="866" height="768" alt="image" src="https://github.com/user-attachments/assets/69b02ce7-795b-41bb-9016-32db28b8adc3" />


## Youth Onboarding

## Youth Dashboard

<img width="866" height="768" alt="image" src="https://github.com/user-attachments/assets/14ad136f-d586-4053-8a61-60a53b0bdb7f" />


## Task Creation


<img width="866" height="768" alt="image" src="https://github.com/user-attachments/assets/9bcc8197-63d3-4b01-8b22-4e71604974c9" />


# 7. GitHub Development Evidence

#### Situation

Several people were working on the same application, so the source code and changes needed to be managed carefully.

#### Task

I needed to use version control to manage source code and track changes to the application.

#### Action

Git and GitHub were used during development to manage source code and track changes.

#### Result

The repository and commit history below show the development work carried out during the project.

## GitHub Repository

<img width="866" height="768" alt="image" src="https://github.com/user-attachments/assets/2e12dbd3-10a5-42cf-9934-011b1d3890be" />

## Commit History

<img width="866" height="768" alt="image" src="https://github.com/user-attachments/assets/c20a93dd-19d1-45ad-b1ed-4120057b8b5b" />


# 8. Skills Developed

#### Situation

Working on the YES Platform exposed me to a real software development project that covered mobile development, backend development, databases, APIs and testing.

#### Task

I needed to build both the technical and professional skills required to contribute as a developer and tester.

#### Action

I applied these skills through development, testing and teamwork on the platform.

#### Result

I developed the following skills.

## Technical Skills

- React Native
- TypeScript
- Python
- Flask
- SQLite
- REST APIs
- Git and GitHub
- Mobile application development
- Frontend/backend integration
- Database integration
- Software testing
- Debugging
- API testing

## Professional Skills

- Communication
- Teamwork
- Problem-solving
- Critical thinking
- Time management
- Task prioritisation
- Quality Assurance
- Requirements analysis

---

# 9. Overall Reflection

#### Situation

The YES Platform project was an important part of my Work Integrated Learning experience because it allowed me to apply concepts that I had previously learned in an academic environment to a practical software development project. One of the biggest differences I experienced was that real software development requires continuous problem-solving.

#### Task

My task was to contribute across both Full-Stack Development and Quality Assurance. This meant implementing features that integrate with the rest of the application, handle unexpected situations and provide the intended experience to the user.

#### Action

I worked on development and testing at the same time. Development taught me how different parts of an application communicate with each other, while QA taught me to question assumptions and look for situations where the application may not behave as expected.

I also applied Agile practices throughout the project. User stories helped connect technical development to user needs. Product and Sprint Backlogs helped organise and prioritise work. Breaking features into smaller tasks made development more manageable, while testing and reflection helped identify areas that could be improved.

#### Result

Overall, the YES Platform helped me grow as both a developer and tester and gave me a better understanding of how software is planned, developed, tested and improved within a professional environment.

---

# 10. Conclusion

#### Situation

The YES Platform brought together several areas of software development, including mobile development, backend development, databases, APIs, matching logic, testing and Agile project management.

#### Task

My goal during my Work Integrated Learning placement was to apply my knowledge in practice and develop the skills needed for a career in software development and Quality Assurance.

#### Action

I contributed as a Full-Stack Developer and QA engineer, worked within an Agile team, and reflected on my work throughout the project.

#### Result

The YES Platform demonstrates the knowledge and practical skills I developed during my Work Integrated Learning experience. I improved my technical abilities while also developing professional skills such as communication, teamwork, critical thinking and problem-solving. The experience has given me a stronger foundation for continuing my career in software development and Quality Assurance.
