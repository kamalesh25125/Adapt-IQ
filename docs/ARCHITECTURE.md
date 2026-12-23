# AdaptIQ — Architecture Notes

This document expands the architecture described in the project's structure/design submission. It records the **proposed design**, not a claim that all components have been implemented.

## 1. Architectural style

AdaptIQ is designed as a microservices-based application. Student, teacher, and administrator interfaces communicate with backend capabilities through a central API Gateway.

The proposed services are:

- **Authentication:** user sign-in and identity-related operations.
- **Assessment:** quiz sessions, attempts, scoring orchestration, and adaptive question selection.
- **Question Bank:** question organization, topic mapping, and difficulty metadata.
- **ML/NLP Analysis:** analysis of learner performance signals and descriptive answers.
- **Progress Tracking:** assessment history, topic-level progress, and learner trends.

## 2. High-level request flow

1. A learner opens an assessment through the student interface.
2. The API Gateway routes the request to the Assessment Service.
3. The Assessment Service obtains suitable questions from the Question Bank Service.
4. After submission, assessment results and answer data are made available to the analysis workflow.
5. The ML/NLP Analysis Service is intended to evaluate multiple signals, including accuracy, topic-wise performance, response patterns, and descriptive answers.
6. The assessment logic uses the analysis output to inform future question selection and difficulty.
7. Progress Tracking maintains the learner's assessment history for future personalization.

## 3. Proposed service responsibilities

| Service | Inputs | Outputs / responsibility |
|---|---|---|
| API Gateway | Client requests | Routes requests to backend services |
| Authentication | Credentials and identity data | Authenticated user context |
| Assessment | Quiz requests, answers, question metadata | Assessment attempts and results |
| Question Bank | Topic, question type, difficulty | Questions for an assessment |
| ML/NLP Analysis | Scores, accuracy, response patterns, descriptive answers | Analysis signals for personalization |
| Progress Tracking | Assessment results and analysis | Learner history and progress views |

## 4. Adaptivity signals

The project abstract and review presentation identify these signals:

- Test scores and assessment history.
- Answer accuracy.
- Response patterns.
- Topic-wise performance.
- Descriptive-answer analysis using NLP.

The intention is to combine these signals to estimate learner understanding and adapt the type and difficulty of subsequent questions. The final algorithm, weighting, model selection, and thresholds need to be documented alongside the implemented code and evaluation.

## 5. Supporting infrastructure in the design

| Component | Proposed purpose |
|---|---|
| Docker | Package application services and dependencies |
| Kubernetes | Orchestrate containers and support deployment operations |
| AWS | Host the application in a cloud environment |
| Redis | Support fast session or cache access |
| Git / GitHub | Version control and collaboration |
| Scrum | Iterative development and review |

These items are described in the submitted design material. Actual configuration and deployment evidence should be added when available.

## 6. Important implementation decisions to document

As implementation progresses, update this document with:

- Service APIs and request/response examples.
- The selected persistent database and data model.
- Authentication and role-based access decisions.
- The exact adaptive question-selection algorithm.
- The NLP model or method used for descriptive answers.
- Dataset sources, privacy considerations, and preprocessing.
- Evaluation methodology, metrics, and limitations.
- Docker build instructions, Kubernetes manifests, and AWS deployment details.

## 7. Current repository status

The public repository currently contains the project abstract, design submission, review presentation, and main README. The complete project archive is linked from the README's **Project documents** section. This repository does not yet provide source-code-based evidence for a running microservices deployment.
