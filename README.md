# AntiGravity Skill Generator & Examples 🚀

A comprehensive repository for building, reviewing, and automating with **AntiGravity Skills**. This project showcases how to extend the agent's capabilities using structured skill definitions, resources, and real-world automation examples.

## 🏗 Project Architecture

```mermaid
graph TD
    A[User Request] --> B[AntiGravity Agent]
    B --> C{Skill Matcher}
    C -->|Test Plans| D[.agent/skills/creating-test-plans]
    C -->|LinkedIn| E[.agent/skills/generating-linkedin-posts]
    C -->|Tweets| F[.agent/skills/generating-tweets]
    C -->|SDET Resumes| G[.agent/skills/creating-sdet-resumes]
    C -->|Code Review| H[.agent/skills/reviewing-selenium-java-code]
    
    D --> D1[resources/test-plan-template.md]
    G --> G1[resources/sdet-resume-template.md]
    H --> H1[resources/code-review-checklist.md]
```

## 🛠 Active Skills

### 1. 📝 Test Plan Creator
Generates professional, standard-compliant test plans for any application.
- **Example Generated:** `vwo-login-test-plan.md`, `gmail-login-test-plan.md`

### 2. 👔 SDET AI-Resume Pro
Optimizes SDET resumes with integrated AI, LLM, and Agentic testing skills.
- **Example Generated:** `sdet-ai-resume-sample.md` (Karan Atreya)

### 3. 🔍 Selenium Java Code Auditor
Performs a deep quality check on automation scripts, identifying flakiness and synchronization issues.
- **Example Generated:** `selenium-java-audit.md`

### 4. 📱 Social Media Automation
- **LinkedIn Generator:** High-impact, dual-variation post creator.
- **Tweet Generator:** Structured "Rule of Five" line-by-line tweet crafter.

## 📂 File Structure
```text
.
├── .agent/skills/skills/      # Compiled Skill Definitions
│   ├── creating-test-plans/
│   ├── creating-sdet-resumes/
│   ├── generating-linkedin-posts/
│   ├── generating-tweets/
│   └── reviewing-selenium-java-code/
├── antigravity-skill-creator.md # Meta-instructions for creating skills
├── README.md                  # This file
└── examples/                  # Generated artifacts
```

## 🚀 Getting Started
To use these skills in your own AntiGravity environment, simply copy the contents of the `.agent/skills` directory into your project's agent folder.

---
**Created & Curated by Karan Atreya**
