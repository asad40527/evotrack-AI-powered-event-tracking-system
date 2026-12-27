# EvoTrack

**AI-powered event tracking and web analytics**  
BS Computer Science · NED University of Engineering & Technology, Karachi · Final-year project, 2025

EvoTrack helps website owners see what visitors do, ask questions about that activity and compare the numbers with what visitors say. It brings together a real-time event dashboard, a conversational assistant, feedback analysis and emailed reports.

[Product tour](#product-tour) · [How it works](#how-it-works) · [Source code](#source-code) · [Project contributions](#project-contributions)

![EvoTrack analytics dashboard](https://github.com/user-attachments/assets/b94bdd2f-7a55-44a1-8804-037d78490b34)

## A question a website owner might ask

> “Visitors are reaching the contact page. How many actually submit the form?”

A site owner can ask the assistant about recorded submissions, check the dashboard for changes in activity and read visitor feedback for clues about what happened. For example, several comments about a confusing field could give the owner a specific part of the form to test.

This example illustrates why we combined event tracking with feedback. A drop in submissions tells the owner **where to look**. A visitor’s comment can suggest **what to investigate**. Neither alone establishes the cause.

## Product tour

### 1. Follow activity in real time

EvoTrack records clicks, scroll depth, session duration, form submissions and navigation between pages. The dashboard lets site owners review these interactions as visitors use the website.

![Real-time event tracking in EvoTrack](https://github.com/user-attachments/assets/50629e25-b721-49dd-bd61-0223dd766ba3)

### 2. Ask questions and receive reports

| Ask the assistant | Review an automated report |
|:--|:--|
| Site owners ask questions in plain English. The assistant uses the website’s analytics to answer them. | EvoTrack summarises activity, highlights potential problems and emails suggested improvements to the site owner. |
| <img src="https://github.com/user-attachments/assets/5b2bce70-d065-4733-9e3d-a3c7d34db3d4" width="330" alt="EvoTrack chatbot answering an analytics question"> | <img src="https://github.com/user-attachments/assets/8170cca0-65d2-4ccf-9ca2-247856e7879c" width="400" alt="Generated analytics report with findings and recommendations"> |

### 3. Compare feedback with behaviour

The sentiment classifier groups positive and negative feedback. Site owners can review recurring complaints alongside event data and decide which issues deserve a closer look.

![EvoTrack sentiment analysis showing visitor feedback](https://github.com/user-attachments/assets/fc541746-600d-4ec1-9399-60b826bcbf05)

<details>
<summary>View the EvoTrack project overview</summary>

![EvoTrack platform overview](https://github.com/user-attachments/assets/7123fd94-b239-4947-b795-5398e809d57c)

</details>

## How it works

The diagram follows the information from the website to the site owner. Arrows show the flow of data across features.

```mermaid
flowchart TD
    W[Website] --> E[Interaction events]
    W --> F[Visitor feedback]
    E --> A[Website analytics]
    F --> S[Sentiment classification]
    A --> D[Interactive dashboard]
    S --> D
    A --> Q[Analytics assistant]
    A --> R[Report generation]
    R --> M[Email to site owner]
```

## Source code

| Component | Where to start | Role |
|:--|:--|:--|
| Demo website | [DummyWebsite](./DummyWebsite/ecommerce-website/anon-ecommerce-website-master/) | Example storefront for exploring visitor interactions |
| Dashboard | [FrontendDashboard](./FrontendDashboard/) | React interface for reviewing activity and feedback |
| Server | [Backend](./Backend/) | Node.js and Express application backed by MongoDB |

The conversational assistant uses **LangChain** and the **OpenAI API** to answer questions about the tracked website.

## Project contributions

EvoTrack was a six-person final-year project at NED University of Engineering & Technology.

**[Asadullah Memon](https://github.com/asad40527) · Team lead and lead AI developer**

- Coordinated the team’s work on event tracking and the analytics dashboard.
- Built the LangChain assistant so site owners could query their website data in everyday language.
- Developed the feedback sentiment classifier and automated the generation and email delivery of analytics reports.
