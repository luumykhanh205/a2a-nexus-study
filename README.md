# A2A Nexus Study: A Multi-Agent Task Orchestration and Evidence Management Framework

## Abstract

This repository presents an academic study and implementation of a multi-agent task orchestration framework designed to coordinate delegated work among autonomous or semi-autonomous software agents. The system focuses on task distribution, worker registration, execution monitoring, evidence collection, and final task validation. Instead of treating agents as isolated conversational components, this project explores how multiple agents can operate within a controlled workflow where every task is tracked, verified, and auditable.

The main objective of this project is to examine how an Agent-to-Agent style architecture can support reliable task execution in software engineering environments. The framework introduces a broker-worker model, in which a central broker manages task lifecycle states while independent workers execute assigned tasks and submit evidence-based results. This design improves transparency, reduces uncontrolled agent behavior, and provides a foundation for future research in distributed AI agent systems.

**Keywords:** Multi-Agent System, Agent-to-Agent Communication, Task Orchestration, Worker Broker, Evidence-Based Validation, AI Software Engineering, Distributed Agent Workflow.

---

## 1. Project Overview

Modern AI agent systems are increasingly used to automate software-related tasks such as code analysis, debugging, documentation generation, repository inspection, and issue resolution. However, when multiple agents are involved, several challenges appear:

* How can tasks be assigned to the correct worker?
* How can the system determine whether a task is completed successfully?
* How can agent outputs be verified with concrete evidence?
* How can execution be isolated to reduce operational risk?
* How can human operators supervise the final decision?

This project addresses these problems by implementing a structured task orchestration framework. The system is designed around the concept of a **broker**, which acts as the central coordination layer between task requesters and workers.

The framework does not only focus on agent communication. It also emphasizes task state management, execution traceability, evidence collection, and final validation. These components are essential for building reliable AI-assisted software engineering systems.

---

## 2. Problem Statement

Traditional AI agents often operate in a single-session environment where the output is returned directly to the user. This approach is simple but limited when agents are required to perform complex, long-running, or collaborative tasks.

In a multi-agent environment, the absence of a coordination layer can lead to several issues:

1. **Unclear task ownership**
   Multiple agents may process overlapping tasks without proper assignment.

2. **Lack of execution visibility**
   The system may not know whether a task is queued, running, completed, failed, or blocked.

3. **Weak result verification**
   Agents may report that a task is completed without providing sufficient evidence.

4. **Unsafe execution environment**
   Automated code modification or command execution may affect the host machine if not isolated.

5. **Limited human control**
   Without a final review layer, incorrect or unsafe outputs may be accepted automatically.

To solve these issues, this project proposes a broker-based architecture that separates task management, worker execution, evidence reporting, and final validation.

---

## 3. Research Objectives

The main objectives of this project are:

* To study the design of a broker-worker architecture for multi-agent task management.
* To implement a task lifecycle model that supports queued, running, completed, failed, and blocked states.
* To examine how evidence can be collected and used to validate task completion.
* To explore isolated execution through container-based task runners.
* To provide a foundation for future research in reliable and auditable AI agent systems.

---

## 4. System Architecture

The system follows a modular architecture consisting of four major layers:

```text
User / Operator
      |
      v
Task Broker
      |
      v
Worker / Agent Layer
      |
      v
Execution Environment
      |
      v
Evidence and Finalization Layer
```

### 4.1 Broker Layer

The broker is responsible for managing the overall task lifecycle. It receives task requests, stores task metadata, assigns work to available workers, tracks worker status, and collects execution evidence.

Main responsibilities include:

* Creating and storing task records.
* Registering workers.
* Managing task queues.
* Tracking worker heartbeat.
* Updating task status.
* Providing APIs for task inspection.
* Supporting final review and reconciliation.

### 4.2 Worker Layer

Workers are independent execution units that receive tasks from the broker. A worker may represent an AI agent, automation script, analysis tool, or code execution component.

Main responsibilities include:

* Polling or receiving tasks from the broker.
* Executing assigned work.
* Reporting progress.
* Submitting completion evidence.
* Returning blocked or failed status when necessary.

### 4.3 Execution Layer

The execution layer is used to run task-specific operations in a controlled environment. For software engineering tasks, this may include repository cloning, command execution, code modification, testing, and report generation.

Container-based execution can be used to improve isolation and reduce risk to the host environment.

### 4.4 Evidence and Finalization Layer

The evidence layer stores the output generated by workers. Instead of accepting a simple message such as “task completed,” the system requires evidence such as:

* Execution logs.
* Test results.
* Generated reports.
* Code changes.
* Pull request references.
* Error descriptions.
* Blocked-task explanations.

The finalization layer then determines whether the task can be accepted, rejected, or returned for further work.

---

## 5. Task Lifecycle

A task in this system may pass through several states:

```text
Created
   ↓
Queued
   ↓
Claimed
   ↓
Running
   ↓
Completed / Failed / Blocked
   ↓
Reviewed
   ↓
Closed
```

### State Descriptions

| State     | Description                                                     |
| --------- | --------------------------------------------------------------- |
| Created   | A task request has been submitted to the system.                |
| Queued    | The task is waiting for an available worker.                    |
| Claimed   | A worker has accepted the task.                                 |
| Running   | The worker is currently processing the task.                    |
| Completed | The worker has finished the task and submitted evidence.        |
| Failed    | The task could not be completed due to an error.                |
| Blocked   | The task requires additional information or human intervention. |
| Reviewed  | The submitted result has been evaluated.                        |
| Closed    | The task lifecycle has ended.                                   |

This lifecycle improves visibility and allows operators to monitor task progress in a structured manner.

---

## 6. Main Features

### 6.1 Task Management

The system supports structured task creation, retrieval, status update, and completion reporting. This allows the broker to maintain a clear record of all assigned work.

### 6.2 Worker Registration

Workers can register with the broker and declare their availability. This allows the system to manage distributed execution units.

### 6.3 Heartbeat Monitoring

Worker heartbeat mechanisms help determine whether a worker is still active. This is important for detecting stale or inactive workers.

### 6.4 Evidence-Based Completion

Each completed task is expected to include evidence. This improves reliability and reduces the risk of accepting unsupported agent responses.

### 6.5 Containerized Execution

The project supports the concept of isolated execution through containers. This is useful when tasks involve code modification, repository cloning, or command-line execution.

### 6.6 Human-Gated Finalization

The system is designed to support human review before final task closure. This helps maintain safety and accountability in agent-assisted workflows.

---

## 7. Project Structure

```text
a2a-nexus-study/
│
├── packages/
│   ├── broker/
│   │   └── Core task broker and orchestration service
│   │
│   ├── docker-runner/
│   │   └── Isolated execution layer for task processing
│   │
│   └── openclaw-plugin-a2a/
│       └── Integration boundary for agent communication
│
├── docs/
│   └── Architecture notes, quickstart instructions, and technical documents
│
├── examples/
│   └── Example workflows and local demonstrations
│
├── contracts/
│   └── Interface and protocol-related definitions
│
├── package.json
│   └── Root workspace configuration
│
└── README.md
    └── Project documentation
```

---

## 8. Technology Stack

| Component               | Technology                                       |
| ----------------------- | ------------------------------------------------ |
| Programming Language    | TypeScript                                       |
| Runtime Environment     | Node.js                                          |
| Package Management      | npm workspaces                                   |
| API Style               | HTTP / JSON-RPC style interfaces                 |
| Validation              | Schema-based validation                          |
| Execution Isolation     | Docker / Podman concept                          |
| Development Environment | Local machine or container-supported environment |

---

## 9. Installation and Local Setup

### 9.1 Prerequisites

Before running the project, make sure the following tools are installed:

* Node.js 22 or later.
* npm.
* Git.
* Docker or Podman, if container execution is required.

### 9.2 Clone the Repository

```bash
git clone https://github.com/luumykhanh205/a2a-nexus-study.git
cd a2a-nexus-study
```

### 9.3 Install Dependencies

```bash
npm ci --ignore-scripts --include=dev
```

### 9.4 Run Quickstart Check

```bash
npm run smoke:quickstart
```

---

## 10. Running the Broker Locally

Move into the broker package:

```bash
cd packages/broker
```

Build the broker:

```bash
npm run build
```

Start the local broker:

```bash
npm run start:local
```

After the broker starts, it should be available on the local machine.

---

## 11. Running a Local Worker

In a new terminal, run a local worker:

```bash
cd packages/broker
```

For Windows PowerShell:

```powershell
$env:LOCAL_A2A_BROKER_URL="http://127.0.0.1:8787"
$env:LOCAL_A2A_WORKER_ID="local-echo-worker"
npm run worker:echo
```

For Linux or macOS:

```bash
LOCAL_A2A_BROKER_URL=http://127.0.0.1:8787 \
LOCAL_A2A_WORKER_ID=local-echo-worker \
npm run worker:echo
```

---

## 12. System Workflow Example

A simplified workflow can be described as follows:

1. A user or operator submits a task.
2. The broker stores the task and places it into a queue.
3. An available worker claims the task.
4. The worker executes the assigned task.
5. The worker submits status updates and evidence.
6. The broker stores the result.
7. A finalizer or human reviewer evaluates the evidence.
8. The task is closed or returned for further action.

This workflow allows the system to maintain a clear connection between task requests, worker actions, and final results.

---

## 13. Academic Significance

This project is academically significant because it demonstrates how multi-agent systems can be structured beyond simple prompt-response interaction. It introduces several important research concepts:

* Distributed agent coordination.
* Task lifecycle modeling.
* Evidence-based output validation.
* Human-in-the-loop supervision.
* Safe execution boundary design.
* Auditable AI-assisted software engineering.

These concepts are highly relevant to current research in autonomous agents, AI workflow automation, and reliable human-AI collaboration.

---

## 14. Limitations

Although the project provides a useful foundation for multi-agent orchestration, several limitations remain:

* The system is mainly designed for experimental and research-oriented use.
* Full production deployment requires stronger security controls.
* Worker behavior still depends on the quality of task design and execution logic.
* Container isolation reduces risk but does not eliminate all security concerns.
* Advanced scheduling, load balancing, and authentication can be improved in future versions.

---

## 15. Future Development

Future improvements may include:

* A web-based dashboard for monitoring tasks and workers.
* More advanced task scheduling strategies.
* Stronger authentication and authorization mechanisms.
* Persistent database integration.
* Better support for long-running agent workflows.
* Automatic report generation after task completion.
* Integration with GitHub Issues and Pull Requests.
* Improved support for evaluation metrics and execution logs.

---

## 16. Conclusion

This repository provides a structured study of multi-agent task orchestration using a broker-worker architecture. The system focuses on reliability, visibility, and evidence-based validation, which are essential for building practical AI agent systems.

By separating task management, worker execution, evidence collection, and final review, the framework offers a clear foundation for future research and development in distributed AI agent workflows.

---

## License

This project is provided for academic and research purposes. Please refer to the license file included in the repository for usage conditions.
