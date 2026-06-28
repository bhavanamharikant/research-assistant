# Project Information

1. Project name: Multi Agent Research Assistant
2. Problem: 
   - User gives a topic 
   - AI research from the multiple sources
   - AI verifies information
   - AI writes a report

<br>
<br>

# Life Cycle


```text
Idea
 │
 ▼
Requirement Analysis
 │
 ▼
Research Technologies
 │
 ▼
System Design
 │
 ▼
Project Planning
 │
 ▼
Environment Setup
 │
 ▼
Build MVP
 │
 ▼
Add AI Agents
 │
 ▼
Add Tools
 │
 ▼
Add Memory
 │
 ▼
Parallel Execution
 │
 ▼
Human Approval
 │
 ▼
Database
 │
 ▼
API
 │
 ▼
Frontend (Optional)
 │
 ▼
Testing
 │
 ▼
Docker
 │
 ▼
Deployment
 │
 ▼
Monitoring
 │
 ▼
Resume + GitHub
```

<br>
<br>

# Starting with Early Design 
```text
User
|
▼
API
|
▼
Graph
|
▼
Planner Agent
|
▼
Search Agent
|
▼
Research Agent
|
▼
Fact Checker
|
▼
Writer
|
▼
Reviewver
|
▼
PDF Generator
```

<br>
<br>

# Identify the components

- API - Recieves user requests 
- Agents - AI workers
- Tools - searc the web, Wikipedia, ArXiv
- Graph - Connects the agents
- Prompts - Stores the prompt templates
- database - Stores the history
- Memory - Stores the conversational context
- Config - API keys and settings
- Utils - Common helper functions

<br>
<br>

# Initial folder structure that i have identified

```text
research-assistant/
│
├── backend/
│   │
│   ├── api/
│   ├── agents/
│   ├── graph/
│   ├── tools/
│   ├── prompts/
│   ├── database/
│   ├── memory/
│   ├── config/
│   ├── utils/
│   │
│   └── main.py
│
├── frontend/
│
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

<br>
<br>

# Adding Git 

## reate a new repository on the command line
```text
echo "# research-assistant" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/bhavanamharikant/research-assistant.git
git push -u origin main
```

## push an existing repository from the command line
```text
git remote add origin https://github.com/bhavanamharikant/research-assistant.git
git branch -M main
git push -u origin main
```

- git add .
