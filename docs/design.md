# College FAQ Helper – Application Design

## 1. Project Overview

College FAQ Helper is a chatbot application that helps students find information about college-related questions such as fees, placements, courses and departments.

## 2. Application Flow

1. Student enters a question in the browser.
2. Flask server receives and validates the question.
3. FAQ search finds the matching section from the FAQ file.
4. AI model generates an answer using only the retrieved FAQ section.
5. Application displays the answer along with its FAQ source.

If no matching FAQ is found, the application displays an unknown-answer message without calling AI.

## 3. File Responsibilities

| File | Responsibility |
|---|---|
| app.py | Flask web routes |
| service.py | Decides the response |
| faq.py | Reads FAQ and searches for matching sections |
| ai.py | Calls the AI model |
| limiter.py | Limits AI calls per minute |
| data/faq.md | Stores approved FAQ information |
| templates/index.html | Displays the webpage |
| static/style.css | Controls webpage design |
| tests/ | Contains automatic tests |

## 4. Web Routes

| Route | Method | Purpose |
|---|---|---|
| / | GET, POST | Displays the webpage |
| /api/ask | POST | Accepts questions and returns JSON |
| /health | GET | Checks application status |

## 5. Design Decisions

- Programming Language: Python
- Framework: Flask
- Search Method: Simple word matching
- AI: AI API
- API Key: Environment variable
- Database: Not required
- Version Control: Git and GitHub

## 6. Failure Handling

### Case 1: FAQ Found
Display the AI-generated answer and FAQ source.

### Case 2: FAQ Not Found
Display: "I do not know. Please contact the office."

### Case 3: AI Unavailable
Display the original matching FAQ text.

## 7. Selected Build Route

- Python
- Flask
- VS Code
- Markdown FAQ file
- AI API
- GitHub

## 8. Approval

Teacher Approval Name: __________

Date: __________

Status: Pending Approval