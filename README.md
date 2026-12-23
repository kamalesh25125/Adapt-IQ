# AdaptIQ — AI-Powered Dynamic Quiz & Personalized Learning System

<p align="center">
  <strong>Adaptive assessments that respond to how each learner understands, improves, and progresses.</strong>
</p>

<p align="center">
  <img alt="Domain" src="https://img.shields.io/badge/Domain-Education%20Technology-2563eb">
  <img alt="AI" src="https://img.shields.io/badge/Focus-AI%20%7C%20ML%20%7C%20NLP-7c3aed">
  <img alt="Architecture" src="https://img.shields.io/badge/Design-Microservices-0f766e">
  <img alt="Status" src="https://img.shields.io/badge/Stage-Academic%20Project-orange">
</p>

AdaptIQ is an academic project that proposes an AI-powered adaptive quiz and personalized learning system. Instead of giving every learner the same fixed quiz, the system is designed to use performance history and multiple learning signals to adjust question difficulty and personalize future assessments.

> **Project stage:** This repository currently contains the project abstract, design submission, and review presentation. The architecture and capabilities below describe the proposed system design; they should not be interpreted as proof that every service or AI model is already implemented or deployed.

## Contents

- [The problem](#the-problem)
- [Project objectives](#project-objectives)
- [How AdaptIQ is designed to work](#how-adaptiq-is-designed-to-work)
- [Proposed system architecture](#proposed-system-architecture)
- [Core modules](#core-modules)
- [Adaptive assessment approach](#adaptive-assessment-approach)
- [Technology and engineering approach](#technology-and-engineering-approach)
- [Detailed architecture notes](#detailed-architecture-notes)
- [Project documents](#project-documents)
- [Repository structure](#repository-structure)
- [Team](#team)
- [Current scope and next steps](#current-scope-and-next-steps)

## The problem

Traditional quiz platforms often present the same questions at the same difficulty level to every student. A fixed assessment may not reflect a learner's changing strengths, weaknesses, pace, or understanding of individual topics.

AdaptIQ explores a more responsive approach: use a learner's assessment history and answer patterns to inform question selection, difficulty adjustment, and personalized learning activities.

## Project objectives

- Analyze test scores, accuracy, response patterns, topic-wise performance, and assessment history.
- Identify learner strengths, weaknesses, and progress over multiple assessments.
- Apply Machine Learning and Natural Language Processing concepts to analyze performance and descriptive answers.
- Adapt question difficulty and question types to the learner's demonstrated understanding.
- Use previous assessment results to personalize future quizzes and learning activities.
- Design the application around iterative development and a scalable deployment architecture.

## How AdaptIQ is designed to work

1. **Learner assessment:** A student attempts objective and descriptive questions.
2. **Performance collection:** The system records assessment scores, accuracy, response patterns, topic-level results, and answer history.
3. **Learning analysis:** The proposed ML/NLP analysis service evaluates performance signals and descriptive responses.
4. **Adaptive decision:** The assessment logic uses the analysis to select an appropriate question type and difficulty.
5. **Personalized next attempt:** Future assessments use the learner's updated performance history.
6. **Progress monitoring:** Students and teachers can review progress and topic-level strengths or areas for improvement.

## Proposed system architecture

The design submission describes a microservices-based architecture with a central API Gateway and separate interfaces for students, teachers, and administrators.

```mermaid
flowchart TB
    U[Students / Teachers / Administrators] --> UI[Web Application Interfaces]
    UI --> GW[Central API Gateway]

    GW --> AUTH[Authentication Service]
    GW --> ASSESS[Assessment Service]
    GW --> QB[Question Bank Service]
    GW --> ANALYSIS[ML / NLP Analysis Service]
    GW --> PROGRESS[Progress Tracking Service]

    ASSESS --> QB
    ASSESS --> ANALYSIS
    ANALYSIS --> PROGRESS
    AUTH --> DATA[(Application Data Store)]
    ASSESS --> DATA
    QB --> DATA
    PROGRESS --> DATA

    CACHE[(Redis - proposed session/cache layer)] -.-> AUTH
    CACHE -.-> ASSESS

    subgraph Delivery["Proposed deployment and delivery"]
      DOCKER[Docker Containers] --> K8S[Kubernetes]
      K8S --> AWS[AWS Cloud Environment]
    end
    GW -. deployed through .-> DOCKER
```

The diagram represents the **design proposal** from the project structure document. Specific implementation choices, service boundaries, data stores, and deployment details may evolve during development.

For a service-by-service explanation and implementation decisions to track, see [Detailed Architecture Notes](docs/ARCHITECTURE.md).

## Core modules

| Module | Intended responsibility |
|---|---|
| Student interface | Attempt quizzes and review personal learning progress |
| Teacher interface | Review learner performance and assessment outcomes |
| Administrator interface | Support system-level administration |
| Authentication service | Manage user authentication |
| Assessment service | Coordinate quiz attempts and assessment workflows |
| Question bank service | Organize and provide assessment questions |
| ML/NLP analysis service | Analyze performance signals and descriptive answers |
| Progress tracking service | Maintain learner progress and assessment history |
| API Gateway | Provide a central entry point for client requests |

## Adaptive assessment approach

AdaptIQ is designed around multiple performance signals rather than a single quiz score.

| Signal | Intended use |
|---|---|
| Test scores | Track overall assessment performance |
| Answer accuracy | Estimate correctness across attempts |
| Response patterns | Identify trends in learner responses |
| Topic-wise performance | Find strengths and learning gaps by topic |
| Assessment history | Track improvement or difficulty over time |
| Descriptive answers | Use NLP-oriented analysis to estimate conceptual understanding |

The intended feedback loop is continuous: assessment results inform analysis, analysis informs the next assessment, and new results update the learner's progress history.

## Technology and engineering approach

The project documents identify the following technologies and practices as part of the proposed engineering approach.

| Technology / practice | Intended role |
|---|---|
| Machine Learning | Analyze learner performance signals |
| Natural Language Processing | Evaluate descriptive answers and conceptual understanding |
| Scrum | Iterative project planning and development |
| Git / GitHub | Version control and team collaboration |
| Docker | Application containerization |
| Kubernetes | Container orchestration and deployment management |
| AWS | Proposed cloud hosting environment |
| Redis | Proposed fast session or cache access |

These are the technologies described in the project documents. This README does not claim that the complete stack is already integrated or running in production.

## Detailed architecture notes

- [Architecture Notes](docs/ARCHITECTURE.md) — proposed service responsibilities, assessment flow, adaptivity signals, and deployment considerations.

## Project documents

The repository includes the academic project material below:

- [Project abstract — ASE Abstract](ASE%20Abstract.docx)
- [Project review presentation](AdaptIQ_Project_Review.pptx)
- [Structure and design submission](AdaptIQ_Structure_Design%20(2).docx)

**Complete project bundle:** [Open AdaptIQ files on Google Drive](https://drive.google.com/drive/folders/1E8M8Snf6AEssxJbMek05INpfnpCLSjqV?usp=sharing)

The shared folder currently contains the `Adapt Iq.zip` project bundle. The link provides access to the shared materials; the archive has not been extracted into this GitHub repository.

## Repository structure

```text
Adapt-IQ/
├── ASE Abstract.docx
├── AdaptIQ_Project_Review.pptx
├── AdaptIQ_Structure_Design (2).docx
├── docs/
│   └── ARCHITECTURE.md
└── README.md
```

## Team

| Contributor | University ID |
|---|---|
| Kamalesh | 2420030156 |
| P. Moukshitha | 2420030164 |

**Project guide:** Dr. Archana Kalidindi  
**Course:** Adaptive Software Engineering (24CI3201)  
**Academic year:** 2026–2027  
**Team size:** 2

## Current scope and next steps

The current GitHub repository is a documentation and project-materials repository. To make the project reproducible and easier to evaluate, the next useful additions are:

- Add the application source code and a clear folder structure.
- Document prerequisites, environment variables, installation, and local run commands.
- Include architecture diagrams that match the implemented services.
- Add representative screenshots or a short demo.
- Document the actual ML/NLP approach, datasets, and evaluation metrics.
- Add automated tests and a repeatable deployment workflow.
- Update this README as proposed components become implemented and validated.

---

*AdaptIQ is developed as a team academic project at KLH CSE. This repository documents the project concept and design materials; implementation status should be verified against the source code and demonstration artifacts.*
