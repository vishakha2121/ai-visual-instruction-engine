# AI Visual Instruction Following Engine
### An AI-Powered Visual Understanding, Instruction Following, and Step-by-Step Task Planning System

<p align="center">
  <strong>Transform Images and Natural Language Instructions into Intelligent, Structured, and Actionable Task Plans.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?logo=react" alt="React"/>
  <img src="https://img.shields.io/badge/Google%20Gemini-Vision%20AI-4285F4?logo=google" alt="Gemini"/>
  <img src="https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite" alt="SQLite"/>
  <img src="https://img.shields.io/badge/Tailwind%20CSS-Styling-06B6D4?logo=tailwindcss" alt="Tailwind CSS"/>
</p>

---

## 1. Project Overview

**AI Visual Instruction Following Engine** is an intelligent multimodal AI application designed to understand visual environments and convert natural language instructions into structured, step-by-step task execution plans.

The system combines computer vision capabilities, large language models, image understanding, and natural language processing to interpret an uploaded image alongside a user's instruction.

Instead of generating generic text-based recommendations, the engine analyzes the visual information available in an image and generates instructions grounded in the visible objects, their positions, and their relationships.

For example, a user can upload an image of a disorganized room and provide the instruction:

"Organize this room and make it look clean."

The system analyzes the image and generates a structured plan containing actionable steps, descriptions, and visual references.

Each generated step is designed to help the user understand:
- What action should be performed.
- Which visible object is relevant.
- Where the object is located in the image.
- How the action contributes to the overall task.
- What should happen next.

The application uses Google's Gemini multimodal AI capabilities to process images and natural language instructions through a cloud-based API.

The architecture is designed to run on standard CPU-based computers without requiring a dedicated GPU or locally hosted large language model.

### Core Objective

The primary objective is to build an intelligent system that connects visual perception with natural language understanding and practical task planning.

The system follows this workflow:

**Image Input → Visual Understanding → Instruction Interpretation → Task Reasoning → Step Generation → Structured Task Plan**

---

## 2. Problem Statement

Traditional task-planning applications generally depend on predefined instructions, static tutorials, or manually created workflows.

However, real-world environments are dynamic.

The same instruction may require different actions depending on the objects, layout, and conditions visible in an image.

Consider the following situations:

- A person wants to organize a room but does not know where to start.
- A user wants to prepare a recipe using ingredients visible in a kitchen image.
- Someone wants to assemble furniture using a reference diagram.
- A user wants to understand the steps required to complete a task shown in a screenshot.
- A person wants to organize tools, equipment, or objects in a workspace.

A conventional instruction system cannot always adapt to these different visual contexts.

This project addresses that limitation by combining visual understanding with natural language instruction following.

### Challenges Addressed

1. Understanding image content rather than processing text alone.
2. Identifying relevant objects and their visual positions.
3. Interpreting user instructions in the context of an uploaded image.
4. Generating logical and sequential task plans.
5. Producing structured and understandable output.
6. Maintaining task history for previously generated plans.
7. Providing an intuitive interface for multimodal interaction.

---

## 3. Project Goals

The major goals of this project are:

- Develop an image-grounded AI instruction-following application.
- Integrate a multimodal Gemini model for image and text understanding.
- Convert natural language instructions into actionable steps.
- Generate visual references for individual task steps.
- Build a modular Python backend using FastAPI.
- Develop an interactive React frontend.
- Implement persistent task history using SQLite.
- Provide image validation and upload management.
- Design REST APIs for frontend-backend communication.
- Implement proper validation, error handling, and logging.
- Maintain a clean and extensible software architecture.

---

## 4. Key Features

### 4.1 Intelligent Image Upload

Users can upload images representing real-world environments, objects, diagrams, or screenshots.

Supported use cases include:

- Room organization.
- Kitchen and food preparation.
- Furniture assembly.
- Workspace organization.
- Object arrangement.
- Visual task interpretation.
- Screenshot-based workflows.

The upload interface can support drag-and-drop functionality, image previews, file validation, and upload progress.

### 4.2 Multimodal AI Understanding

The application combines image input and natural language instructions.

The Gemini vision model analyzes the visual information and interprets the user's request within the context of the uploaded image.

The AI processing pipeline is designed to understand:

- Visible objects.
- Object characteristics.
- Spatial references.
- Relationships between objects.
- Relevant environmental details.
- Task-specific visual information.

### 4.3 Natural Language Instruction Following

Users can provide instructions using ordinary conversational language.

Examples:

- "Clean and organize this room."
- "Prepare a meal using these ingredients."
- "Explain how to assemble this table."
- "Arrange these objects properly."
- "Identify what needs to be done in this workspace."

The system uses the instruction as contextual guidance during visual analysis and plan generation.

### 4.4 Step-by-Step Task Planning

The application converts the AI-generated response into an organized sequence of task steps.

Each step can contain:

| Field | Description |
|---|---|
| Step Number | Position of the step in the sequence |
| Title | Short action-oriented heading |
| Description | Detailed explanation of the action |
| Visual Hint | Reference to the relevant image region or object |
| Estimated Time | Optional estimated completion time |

The generated plan is intended to be easy to read, follow, and understand.

### 4.5 Visual Grounding

Visual grounding connects generated instructions to the actual content of the uploaded image.

For example:

Instead of generating:

"Move the objects."

The system can generate:

"Move the books visible on the right side of the table to the bookshelf."

Visual hints help users understand which objects or regions are relevant to each action.

Important: Visual hints are AI-generated interpretations, not guaranteed pixel-level object detection or verified coordinates.

### 4.6 Task History Management

The application maintains a record of previously generated task plans.

Users can access historical information such as:

- Original instruction.
- Uploaded image reference.
- Generated task summary.
- Task status.
- Creation timestamp.
- Associated task steps.

This functionality allows users to review previous planning sessions.

### 4.7 Responsive User Interface

The React frontend is designed to provide an intuitive workspace.

Potential interface elements include:

- Navigation bar.
- Image upload area.
- Image preview.
- Instruction input.
- Example prompts.
- AI generation indicator.
- Step-by-step timeline.
- Task history sidebar.
- Plan actions.
- Loading and error states.
- Responsive layouts.

### 4.8 Structured AI Responses

The application uses structured output instructions to encourage consistent AI responses.

Example:

```json
{
  "summary": "Organize the workspace by grouping similar objects.",
  "steps": [
    {
      "step": 1,
      "title": "Identify the objects",
      "description": "Review the visible items and identify which objects belong together.",
      "visual_hint": "Objects distributed across the desk."
    },
    {
      "step": 2,
      "title": "Group similar items",
      "description": "Arrange objects according to their categories and usage.",
      "visual_hint": "Items located near the center of the desk."
    },
    {
      "step": 3,
      "title": "Organize the workspace",
      "description": "Place frequently used objects within easy reach.",
      "visual_hint": "Main working area of the desk."
    }
  ]
}
```

The backend validates and processes the returned structure before storing or displaying it.

---

## 5. Technology Stack

The project uses a modern full-stack architecture.

### Backend Technologies

| Technology | Purpose |
|---|---|
| Python 3.10+ | Primary backend language |
| FastAPI | REST API development |
| SQLAlchemy | Database ORM |
| SQLite | Persistent application storage |
| Pydantic | Request and response validation |
| Google Gemini API | Multimodal image and text understanding |
| Pillow | Image processing |
| Python Multipart | Image upload handling |
| Uvicorn | ASGI application server |
| Python Logging | Application logging |

### Frontend Technologies

| Technology | Purpose |
|---|---|
| React 18 | Component-based UI |
| Vite | Frontend development and build tooling |
| JavaScript | Frontend application logic |
| Tailwind CSS | Responsive styling |
| Axios | HTTP communication |
| Lucide React | Icon library |
| Framer Motion | UI animations |

### Database

SQLite is used as the initial database because it is lightweight, file-based, and requires minimal configuration.

SQLAlchemy provides an ORM layer for database operations.

### AI Integration

Google Gemini provides multimodal capabilities for interpreting image and text inputs.

The model name must be configured according to the model currently available to the API key.

---

## 6. System Architecture

The application follows a modular client-server architecture.

### High-Level Architecture

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B --> C[Image Upload]
    B --> D[Instruction Input]
    C --> E[FastAPI Backend]
    D --> E
    E --> F[Image Validation]
    F --> G[Prompt Builder]
    G --> H[Gemini Multimodal API]
    H --> I[AI Response]
    I --> J[Plan Parser and Validator]
    J --> K[Task Service]
    K --> L[(SQLite Database)]
    K --> M[Structured Task Plan]
    M --> B
    B --> N[Step Timeline and History]
```

### Architecture Explanation

**1. Presentation Layer**

The React frontend collects user input and displays the generated task plan.

**2. API Layer**

FastAPI receives frontend requests and manages communication between the frontend, AI services, and database.

**3. Image Processing Layer**

The image service validates uploaded files and prepares them for AI processing.

**4. Prompt Engineering Layer**

The prompt builder combines the user's instruction with the required output structure and relevant task-planning guidelines.

**5. AI Processing Layer**

The Gemini API receives the image and instruction and generates a contextual response.

**6. Plan Processing Layer**

The plan service parses and validates the generated response.

**7. Persistence Layer**

SQLAlchemy stores task information and associated steps in SQLite.

**8. Response Layer**

The API returns structured task information to the frontend for presentation.

---

## 7. Complete Project Structure

The following structure represents the intended modular organization of the project.

```text
ai-visual-instruction-engine/
│
├── README.md
├── .gitignore
├── .env.example
├── docker-compose.yml
│
├── backend/
│   ├── requirements.txt
│   ├── run.py
│   ├── alembic.ini
│   │
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── database.py
│   │   │
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   ├── user.py
│   │   │   ├── task.py
│   │   │   └── image.py
│   │   │
│   │   ├── schemas/
│   │   │   ├── __init__.py
│   │   │   ├── task_schema.py
│   │   │   ├── step_schema.py
│   │   │   └── image_schema.py
│   │   │
│   │   ├── routers/
│   │   │   ├── __init__.py
│   │   │   ├── task_router.py
│   │   │   ├── image_router.py
│   │   │   ├── plan_router.py
│   │   │   └── health_router.py
│   │   │
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── gemini_service.py
│   │   │   ├── prompt_builder.py
│   │   │   ├── image_service.py
│   │   │   ├── plan_service.py
│   │   │   └── task_service.py
│   │   │
│   │   ├── utils/
│   │   │   ├── __init__.py
│   │   │   ├── file_utils.py
│   │   │   ├── image_utils.py
│   │   │   ├── logger.py
│   │   │   └── exceptions.py
│   │   │
│   │   ├── middleware/
│   │   │   ├── __init__.py
│   │   │   ├── error_handler.py
│   │   │   └── request_logger.py
│   │   │
│   │   └── core/
│   │       ├── __init__.py
│   │       ├── constants.py
│   │       └── security.py
│   │
│   ├── uploads/
│   │   └── .gitkeep
│   │
│   ├── database/
│   │   ├── app.db
│   │   ├── schema.sql
│   │   └── seed.sql
│   │
│   ├── tests/
│   │   ├── __init__.py
│   │   ├── test_health.py
│   │   ├── test_image_upload.py
│   │   ├── test_plan_generation.py
│   │   └── test_tasks.py
│   │
│   └── scripts/
│       ├── init_db.py
│       └── test_gemini.py
│
├── frontend/
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── index.html
│   │
│   ├── public/
│   │   ├── favicon.svg
│   │   └── logo.svg
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       │
│       ├── api/
│       │   ├── axiosClient.js
│       │   ├── taskApi.js
│       │   ├── imageApi.js
│       │   └── planApi.js
│       │
│       ├── components/
│       │   ├── layout/
│       │   │   ├── Navbar.jsx
│       │   │   ├── Sidebar.jsx
│       │   │   ├── Footer.jsx
│       │   │   └── Layout.jsx
│       │   │
│       │   ├── upload/
│       │   │   ├── ImageUploader.jsx
│       │   │   ├── ImagePreview.jsx
│       │   │   └── UploadProgress.jsx
│       │   │
│       │   ├── instruction/
│       │   │   ├── InstructionInput.jsx
│       │   │   └── ExamplePrompts.jsx
│       │   │
│       │   ├── plan/
│       │   │   ├── PlanViewer.jsx
│       │   │   ├── StepCard.jsx
│       │   │   ├── StepTimeline.jsx
│       │   │   ├── PlanHeader.jsx
│       │   │   └── PlanActions.jsx
│       │   │
│       │   ├── history/
│       │   │   ├── HistoryList.jsx
│       │   │   ├── HistoryItem.jsx
│       │   │   └── HistoryEmpty.jsx
│       │   │
│       │   └── common/
│       │       ├── Button.jsx
│       │       ├── Card.jsx
│       │       ├── Spinner.jsx
│       │       ├── Toast.jsx
│       │       ├── Modal.jsx
│       │       ├── Badge.jsx
│       │       ├── EmptyState.jsx
│       │       └── ErrorBoundary.jsx
│       │
│       ├── pages/
│       │   ├── HomePage.jsx
│       │   ├── HistoryPage.jsx
│       │   ├── TaskDetailPage.jsx
│       │   └── NotFoundPage.jsx
│       │
│       ├── hooks/
│       │   ├── useImageUpload.js
│       │   ├── usePlanGeneration.js
│       │   ├── useTasks.js
│       │   └── useToast.js
│       │
│       ├── context/
│       │   ├── ThemeContext.jsx
│       │   └── ToastContext.jsx
│       │
│       ├── utils/
│       │   ├── formatters.js
│       │   ├── validators.js
│       │   └── constants.js
│       │
│       └── assets/
│           ├── images/
│           │   └── hero-bg.svg
│           └── icons/
│               ├── upload.svg
│               ├── sparkle.svg
│               └── history.svg
│
└── docs/
    ├── API_DOCUMENTATION.md
    ├── ARCHITECTURE.md
    ├── SETUP_GUIDE.md
    └── screenshots/
        └── .gitkeep
```

Note: This is the planned project architecture. Optional modules such as authentication, migrations, and Docker should only be considered implemented when their corresponding files and functionality are present in the repository.

---

## 8. Backend Architecture

The backend is built using FastAPI and follows a service-oriented structure.

### 8.1 FastAPI Application

The main application initializes the API server, configures CORS, registers routers, and manages application startup.

Responsibilities:

- Initialize FastAPI.
- Configure middleware.
- Register API endpoints.
- Initialize database dependencies.
- Configure application metadata.
- Handle global exceptions.

### 8.2 Configuration Management

The configuration module manages application settings using environment variables.

Example settings include:

- Gemini API key.
- Gemini model name.
- Database URL.
- Upload directory.
- Maximum image size.
- Allowed image formats.
- Frontend origin.

### 8.3 Database Management

SQLAlchemy provides the database connection and session management.

The database layer is responsible for:

- Creating database sessions.
- Managing transactions.
- Providing database dependencies.
- Closing sessions properly.
- Supporting model operations.

### 8.4 Routing Layer

The application separates API endpoints into independent routers.

| Router | Responsibility |
|---|---|
| task_router.py | Task retrieval and management |
| image_router.py | Image upload and validation |
| plan_router.py | AI-powered task plan generation |
| health_router.py | Application health monitoring |

### 8.5 Service Layer

The service layer contains the primary business logic.

**Gemini Service**

Communicates with Google's Gemini API and handles multimodal requests.

**Prompt Builder**

Creates contextual prompts that combine visual information, user instructions, and output formatting requirements.

**Image Service**

Validates and manages uploaded images.

**Plan Service**

Processes AI responses and converts them into structured task plans.

**Task Service**

Handles task creation, retrieval, updating, and persistence.

---

## 9. AI and Prompt Engineering

Prompt engineering is an important component of this project because the quality and structure of generated task plans depend on how the model receives instructions.

### AI Processing Pipeline

1. Receive an uploaded image.
2. Receive the user's natural language instruction.
3. Validate the image and input.
4. Construct the multimodal prompt.
5. Submit image and text to Gemini.
6. Receive the generated response.
7. Parse the structured output.
8. Validate task steps.
9. Store the generated plan.
10. Return the result to the frontend.

### Example Prompt Template

```text
You are an intelligent visual instruction-following
and task-planning assistant.

Your objective is to analyze the supplied image and
generate a practical task plan based on the user's
natural language instruction.

USER INSTRUCTION:
{instruction}

TASK REQUIREMENTS:

1. Carefully analyze the visible image.
2. Identify objects relevant to the instruction.
3. Consider the spatial arrangement of visible objects.
4. Generate logical and sequential actions.
5. Make every step specific and understandable.
6. Include visual references wherever possible.
7. Avoid introducing objects that are not supported
   by the image or the user's instruction.
8. Do not invent visual details.
9. Mention uncertainty when visual information is unclear.
10. Return valid structured JSON.

EXPECTED OUTPUT:

{
  "summary": "Short description of the complete plan",
  "steps": [
    {
      "step": 1,
      "title": "Action title",
      "description": "Detailed action description",
      "visual_hint": "Relevant visible object or image region"
    }
  ]
}
```

### AI Response Validation

The backend should not assume that every model response will contain valid JSON.

Recommended validation procedures:

- Remove unwanted formatting wrappers when appropriate.
- Parse JSON safely.
- Verify required fields.
- Check that steps are represented as a list.
- Validate step numbers.
- Handle empty responses.
- Handle missing descriptions.
- Reject malformed output.
- Provide meaningful error messages.

### Important AI Limitation

The model may occasionally misinterpret objects, positions, or spatial relationships.

Generated plans should therefore be treated as AI-assisted suggestions rather than guaranteed instructions.

Users should independently verify safety-sensitive actions before performing them.

---

## 10. Database Design

The application uses SQLite for persistent storage.

### Database Tables

#### 10.1 tasks

Stores the main task information.

| Column | Description |
|---|---|
| id | Primary key |
| image_filename | Stored image filename |
| instruction | Original user instruction |
| status | Current task status |
| summary | AI-generated task summary |
| created_at | Task creation timestamp |
| updated_at | Last update timestamp |

Possible task statuses:

- pending
- processing
- completed
- failed

#### 10.2 task_steps

Stores individual steps associated with a task.

| Column | Description |
|---|---|
| id | Primary key |
| task_id | Foreign key referencing tasks |
| step_number | Position in the plan |
| title | Step title |
| description | Detailed instructions |
| visual_hint | Image-based visual reference |
| estimated_time | Optional estimated duration |

#### 10.3 uploaded_images

Stores metadata associated with uploaded images.

| Column | Description |
|---|---|
| id | Primary key |
| filename | Stored filename |
| original_name | Original uploaded filename |
| size_bytes | File size |
| mime_type | Image content type |
| uploaded_at | Upload timestamp |

### Entity Relationship Diagram

```mermaid
erDiagram
    TASKS ||--o{ TASK_STEPS : contains
    TASKS ||--o| UPLOADED_IMAGES : references

    TASKS {
        int id PK
        string image_filename
        string instruction
        string status
        string summary
        datetime created_at
        datetime updated_at
    }

    TASK_STEPS {
        int id PK
        int task_id FK
        int step_number
        string title
        text description
        string visual_hint
        string estimated_time
    }

    UPLOADED_IMAGES {
        int id PK
        string filename
        string original_name
        int size_bytes
        string mime_type
        datetime uploaded_at
    }
```

---

## 11. API Documentation

The backend exposes RESTful endpoints for image processing, task planning, and task management.

The following endpoints represent the intended API design. Confirm their availability against the actual router implementation.

### Base URL

```text
http://localhost:8000
```

### 11.1 Health Check

**GET /api/health**

Checks whether the backend is running.

Example response:

```json
{
  "status": "healthy",
  "message": "AI Visual Instruction Engine API is running"
}
```

### 11.2 Image Upload

**POST /api/images/upload**

Uploads an image for processing.

Content type:

```text
multipart/form-data
```

Expected input:

```text
file: image file
```

Possible response:

```json
{
  "message": "Image uploaded successfully",
  "filename": "workspace_image.png"
}
```

### 11.3 Generate Task Plan

**POST /api/plan/generate**

Generates a structured task plan using an image and a natural language instruction.

Expected input:

```text
multipart/form-data

file: uploaded image
instruction: Organize this workspace
```

Example response:

```json
{
  "task_id": 101,
  "status": "completed",
  "summary": "Organize the workspace into functional sections.",
  "steps": [
    {
      "step": 1,
      "title": "Inspect the workspace",
      "description": "Review the visible objects and identify their purpose.",
      "visual_hint": "Entire desk area"
    },
    {
      "step": 2,
      "title": "Group similar objects",
      "description": "Place related items together.",
      "visual_hint": "Objects located around the center of the desk"
    }
  ]
}
```

### 11.4 Get All Tasks

**GET /api/tasks**

Retrieves previously created tasks.

### 11.5 Get Task by ID

**GET /api/tasks/{task_id}**

Retrieves a particular task and its associated steps.

### 11.6 Delete Task

**DELETE /api/tasks/{task_id}**

Deletes a task and its associated information according to the implemented database relationship rules.

---

## 12. Frontend Architecture

The frontend uses React and Vite.

The application is divided into reusable components to improve maintainability and separation of concerns.

### Main Pages

**Home Page**

The primary workspace for uploading images and generating task plans.

**History Page**

Displays previously generated plans.

**Task Detail Page**

Displays the complete details of an individual task.

**Not Found Page**

Handles invalid application routes.

### Important Components

| Component | Responsibility |
|---|---|
| ImageUploader | Image selection and drag-and-drop |
| ImagePreview | Uploaded image preview |
| InstructionInput | Collects user instructions |
| ExamplePrompts | Displays sample instructions |
| PlanViewer | Displays the complete plan |
| StepCard | Displays an individual task step |
| StepTimeline | Shows sequential task execution |
| PlanActions | Provides copy and download actions |
| HistoryList | Displays previous tasks |
| Spinner | Loading indicator |
| Toast | User notifications |
| ErrorBoundary | Handles frontend rendering errors |

### User Interaction Flow

1. The user opens the application.
2. The home page displays the image upload interface.
3. The user selects or drops an image.
4. The frontend displays an image preview.
5. The user enters an instruction.
6. The user starts plan generation.
7. The frontend sends the image and instruction to FastAPI.
8. The backend processes the request using Gemini.
9. The generated task plan is returned.
10. The frontend displays the result as a stepwise timeline.
11. The task becomes available in history when successfully persisted.

---

## 13. Installation and Setup

### Prerequisites

Install the following tools before running the project:

| Software | Requirement |
|---|---|
| Python | 3.10 or higher |
| Node.js | Compatible LTS version |
| npm | Compatible with installed Node.js |
| Git | Latest stable version |
| Google AI Studio | Gemini API key |
| Code Editor | Visual Studio Code recommended |

No dedicated GPU is required because AI inference is performed through the Gemini cloud API.

### Step 1: Clone the Repository

```bash
git clone https://github.com/vishakha2121/ai-visual-instruction-engine.git

cd ai-visual-instruction-engine
```

### Step 2: Configure the Backend

Open a terminal inside the backend directory.

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Alternatively, use Command Prompt:

```cmd
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Step 3: Configure Environment Variables

Create a `.env` file inside the backend directory.

Example:

```env
GEMINI_API_KEY=your_gemini_api_key_here

GEMINI_MODEL=your_supported_gemini_model

DATABASE_URL=sqlite:///./database/app.db

UPLOAD_DIR=uploads

MAX_UPLOAD_SIZE=10485760

ALLOWED_ORIGINS=http://localhost:5173
```

Replace the example API key and model with valid values supported by your Gemini account.

Never commit the real `.env` file to GitHub.

### Step 4: Obtain a Gemini API Key

1. Visit Google AI Studio.
2. Open the API key section.
3. Create an API key.
4. Copy the generated key.
5. Add it to the backend `.env` file.
6. Verify that the configured model is available to your API key.

Official resource:

https://aistudio.google.com/app/apikey

### Step 5: Initialize the Database

Run the database initialization script if it is included:

```bash
python scripts/init_db.py
```

Alternatively, start the application if database tables are configured to initialize automatically.

### Step 6: Start the Backend

From the backend directory:

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The backend should be accessible at:

```text
http://localhost:8000
```

FastAPI Swagger documentation:

```text
http://localhost:8000/docs
```

ReDoc documentation:

```text
http://localhost:8000/redoc
```

### Step 7: Configure the Frontend

Open a second terminal.

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create a frontend `.env` file if the application uses an environment-based API URL.

Example:

```env
VITE_API_BASE_URL=http://localhost:8000
```

### Step 8: Start the Frontend

```bash
npm run dev
```

The Vite development server normally runs at:

```text
http://localhost:5173
```

### Step 9: Open the Application

Open the frontend URL in your browser:

```text
http://localhost:5173
```

Ensure that both backend and frontend servers are running.

---

## 14. Example Use Cases

### Use Case 1: Room Organization

**Input:** Photograph of a messy room.

**Instruction:** "Help me organize this room."

Expected planning behavior:

1. Analyze the visible room.
2. Identify objects that need organization.
3. Group related objects.
4. Prioritize cleaning and arranging activities.
5. Generate an ordered plan.

### Use Case 2: Food Preparation

**Input:** Photograph of kitchen ingredients.

**Instruction:** "Suggest a dish and explain how to prepare it."

Expected planning behavior:

1. Identify visible ingredients.
2. Interpret the requested cooking task.
3. Generate a suitable preparation sequence.
4. Explain each step clearly.
5. Mention missing ingredients or uncertainties when necessary.

Users should verify ingredient suitability and food safety independently.

### Use Case 3: Furniture Assembly

**Input:** Furniture assembly reference image.

**Instruction:** "Explain how to assemble this table."

Expected planning behavior:

1. Interpret visible components.
2. Identify relevant assembly relationships.
3. Generate an ordered assembly plan.
4. Reference visible parts.
5. Highlight uncertainty where the image is insufficient.

The generated plan should not replace official assembly documentation or safety instructions.

### Use Case 4: Workspace Organization

**Input:** Photograph of a desk or office workspace.

**Instruction:** "Arrange this workspace for better productivity."

Expected planning behavior:

1. Review the workspace.
2. Identify visible items.
3. Group related objects.
4. Suggest a practical arrangement.
5. Produce a structured sequence of actions.

### Use Case 5: Screenshot-Based Instructions

**Input:** Screenshot of an application or interface.

**Instruction:** "Explain how to complete this task."

Expected planning behavior:

1. Interpret visible interface elements.
2. Identify relevant controls.
3. Understand the requested operation.
4. Generate sequential navigation guidance.
5. Explain the expected result.

---

## 15. Error Handling and Validation

Reliable error handling is essential for multimodal applications.

The backend should validate requests before invoking the external AI service.

### Image Validation

Recommended checks:

- File extension.
- MIME type.
- Actual image decoding.
- Maximum upload size.
- Empty file handling.
- Corrupted image handling.
- Filename sanitization.

### API Error Handling

| HTTP Status | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 400 | Invalid request |
| 404 | Resource not found |
| 413 | File too large |
| 422 | Validation error |
| 429 | API rate limit exceeded |
| 500 | Internal server error |
| 502 | External AI service failure |
| 503 | Service temporarily unavailable |

### AI Service Error Handling

The application should account for:

- Invalid API credentials.
- Unsupported model configuration.
- API quota limitations.
- Network interruptions.
- Request timeouts.
- Invalid model responses.
- Malformed JSON.
- Missing generated task steps.

The frontend should communicate errors clearly without exposing sensitive backend information.

---

## 16. Testing Strategy

Testing helps verify that individual application modules behave correctly.

### Backend Testing

Recommended test modules:

**test_health.py**

- Verify health endpoint.
- Verify API availability.

**test_image_upload.py**

- Test valid image uploads.
- Test unsupported file formats.
- Test oversized files.
- Test corrupted image handling.

**test_plan_generation.py**

- Test request validation.
- Test prompt construction.
- Test AI response parsing.
- Test invalid AI responses.

**test_tasks.py**

- Test task creation.
- Test task retrieval.
- Test task history.
- Test task deletion.

### Frontend Testing

Recommended test scenarios:

- Image selection.
- Drag-and-drop upload.
- Image preview.
- Instruction validation.
- Loading state.
- Successful plan rendering.
- API error display.
- History navigation.
- Responsive behavior.

### Integration Testing

Verify the complete application flow:

```text
React Frontend
      |
      v
Image and Instruction Submission
      |
      v
FastAPI Endpoint
      |
      v
Image Validation
      |
      v
Gemini API
      |
      v
Structured AI Response
      |
      v
SQLite Persistence
      |
      v
Frontend Plan Display
```

External API integration tests should use mocked Gemini responses when deterministic test results are required.

---

## 17. Security Considerations

Security is an important consideration when accepting image uploads and communicating with external AI services.

Recommended practices:

1. Store API keys in environment variables.
2. Never expose Gemini credentials in frontend code.
3. Add `.env` files to `.gitignore`.
4. Validate uploaded files.
5. Limit image file sizes.
6. Sanitize filenames.
7. Restrict CORS to trusted origins.
8. Avoid logging API keys or sensitive request data.
9. Use controlled error responses.
10. Apply request timeouts.
11. Validate all user inputs.
12. Configure appropriate upload storage permissions.
13. Avoid permanently retaining uploaded images without a clear requirement.
14. Implement authentication and authorization before supporting multiple private users.

### Data Privacy

Uploaded images may contain personal or confidential information.

Users should avoid uploading sensitive images unless they understand the data handling and applicable privacy policies of the application and external AI provider.

---

## 18. Performance Considerations

The project is designed to work on CPU-based development systems.

Because image interpretation and language reasoning are handled by the cloud-based Gemini API, the local computer does not need to run a large vision-language model.

Performance can depend on:

- Uploaded image resolution.
- Image file size.
- Network speed.
- Gemini API response latency.
- Model availability.
- API quotas.
- Database operations.
- Frontend rendering complexity.

Potential optimizations include:

- Resizing excessively large images.
- Compressing images when appropriate.
- Limiting upload sizes.
- Reusing database sessions correctly.
- Avoiding unnecessary frontend re-renders.
- Using asynchronous API operations.
- Implementing request timeouts.
- Providing clear processing indicators.

No fixed latency or accuracy benchmark is claimed without measured evaluation results.

---

## 19. User Interface Design

The suggested visual direction is a modern AI workspace with a dark interface and indigo-violet accents.

### Design Elements

**Color Palette**

| Element | Suggested Color |
|---|---|
| Primary Background | `#0F172A` |
| Primary Accent | `#6366F1` |
| Secondary Accent | `#8B5CF6` |
| Highlight | `#06B6D4` |
| Card Background | `#1E293B` |
| Main Text | `#F8FAFC` |

### Interface Components

- Modern navigation bar.
- Interactive image upload panel.
- Image preview with clear controls.
- Instruction editor.
- AI generation button.
- Animated loading indicator.
- Structured step cards.
- Vertical task timeline.
- Task history panel.
- Light and dark theme options.

### User Experience Principles

- Keep the main workflow simple.
- Make important actions easy to identify.
- Display meaningful progress indicators.
- Avoid unnecessary navigation.
- Make generated steps readable.
- Provide clear error messages.
- Maintain responsive behavior across screen sizes.

---

## 20. Deployment Architecture

The project can be extended from local development to cloud deployment.

A potential deployment architecture is:

```mermaid
flowchart TD
    A[User Browser] --> B[React Application]
    B --> C[Hosted Frontend]
    C --> D[FastAPI Backend]
    D --> E[Gemini API]
    D --> F[Database]
    D --> G[Image Storage]
```

### Frontend Deployment

Potential hosting platforms:

- Vercel.
- Netlify.
- Cloudflare Pages.

### Backend Deployment

Potential hosting platforms:

- AWS EC2.
- Render.
- Railway.
- Google Cloud Run.

### Database Deployment

SQLite is appropriate for local development and small practice applications.

For production environments involving concurrent users, stronger availability requirements, or multiple backend instances, PostgreSQL is a more suitable option.

### Image Storage

For production deployment, object storage can replace local image storage.

Possible options include:

- Amazon S3.
- Google Cloud Storage.
- Cloudflare R2.

Deployment requires appropriate environment variables, storage permissions, CORS configuration, and API access controls.

---

## 21. Current Scope and Limitations

This project is designed as a practical multimodal AI development application.

Its current intended capabilities include:

- Image-based input.
- Natural language instruction processing.
- Gemini-powered visual understanding.
- Structured task plan generation.
- Persistent task history.
- REST API communication.
- Responsive frontend presentation.

The following capabilities are not automatically guaranteed by the current architecture:

- Pixel-level object localization.
- Bounding-box detection.
- Real-time video understanding.
- Autonomous physical task execution.
- Robotic control.
- Guaranteed correctness of generated instructions.
- Verified task completion.
- Multi-user authentication.
- Production-grade distributed infrastructure.

These capabilities would require additional implementation and testing.

---

## 22. Future Enhancements

The architecture provides opportunities for further development.

### 22.1 Object Detection Integration

Integrate an object detection model to identify individual objects and generate more precise visual references.

### 22.2 Bounding Box Visualization

Display bounding boxes around relevant image regions.

This would help users understand exactly which objects are referenced by individual steps.

### 22.3 Interactive Task Editing

Allow users to:

- Edit generated steps.
- Add new steps.
- Delete unnecessary steps.
- Reorder actions.
- Mark steps as completed.
- Regenerate individual steps.

### 22.4 Task Progress Tracking

Introduce a task execution interface with:

- Pending steps.
- Completed steps.
- In-progress steps.
- Overall progress.
- Completion summaries.

### 22.5 Voice-Based Instructions

Add speech-to-text functionality so users can provide instructions through voice input.

### 22.6 Multilingual Support

Support multiple languages for instruction processing and generated plans.

### 22.7 Video-Based Task Planning

Extend image input into video-based understanding to interpret sequences of actions and changing environments.

### 22.8 Personalized Task Planning

Introduce user preferences to adapt the complexity, level of detail, and presentation of generated instructions.

### 22.9 Export Functionality

Allow users to export generated plans as:

- PDF documents.
- Markdown files.
- Text files.
- JSON data.

### 22.10 Advanced Evaluation

Develop an evaluation framework to measure:

- Instruction relevance.
- Visual grounding quality.
- Step completeness.
- Logical ordering.
- Object-reference accuracy.
- Response consistency.

---

## 23. Development Roadmap

| Phase | Development Activity | Status |
|---|---|---|
| Phase 1 | Project architecture and planning | Planned |
| Phase 2 | FastAPI backend development | Planned |
| Phase 3 | SQLite database integration | Planned |
| Phase 4 | Gemini multimodal integration | Planned |
| Phase 5 | Image upload functionality | Planned |
| Phase 6 | AI task plan generation | Planned |
| Phase 7 | React frontend development | Planned |
| Phase 8 | Backend and frontend integration | Planned |
| Phase 9 | Testing and validation | Planned |
| Phase 10 | Documentation and deployment | Planned |

Update these statuses according to actual development progress.

---

## 24. Environment Configuration Reference

### Backend `.env.example`

```env
# Application
APP_NAME=AI Visual Instruction Following Engine
APP_ENV=development
DEBUG=True

# Gemini Configuration
GEMINI_API_KEY=replace_with_your_api_key
GEMINI_MODEL=replace_with_supported_model

# Database
DATABASE_URL=sqlite:///./database/app.db

# Image Upload
UPLOAD_DIR=uploads
MAX_UPLOAD_SIZE=10485760

# Frontend CORS
ALLOWED_ORIGINS=http://localhost:5173
```

### Frontend `.env.example`

```env
VITE_API_BASE_URL=http://localhost:8000
```

Never store actual credentials in example environment files.

---

## 25. GitHub Repository

**Repository Name:** `ai-visual-instruction-engine`

**GitHub Owner:** `vishakha2121`

**Repository URL:**

https://github.com/vishakha2121/ai-visual-instruction-engine

The repository should contain:

- Backend source code.
- Frontend source code.
- Database schema reference.
- Environment example files.
- Automated tests.
- API documentation.
- Architecture documentation.
- Installation instructions.
- Screenshots of the application.

---

## 26. Git Commands for Uploading to GitHub

Run the following commands from the project root directory.

```bash
git init
git add .
git commit -m "Initial commit: AI Visual Instruction Following Engine"
git branch -M main
git remote add origin https://github.com/vishakha2121/ai-visual-instruction-engine.git
git push -u origin main
```

If the GitHub remote already exists, update it instead of adding it again:

```bash
git remote set-url origin https://github.com/vishakha2121/ai-visual-instruction-engine.git
```

For future updates:

```bash
git add .
git commit -m "Update AI Visual Instruction Engine"
git push origin main
```

### Recommended `.gitignore`

```gitignore
# Python
__pycache__/
*.py[cod]
*.pyo
venv/
.venv/
.pytest_cache/

# Environment variables
.env
.env.*
!.env.example

# Database
*.db
*.sqlite
*.sqlite3

# Uploaded files
backend/uploads/*
!backend/uploads/.gitkeep

# Node
node_modules/
frontend/node_modules/
frontend/dist/

# Build files
dist/
build/

# IDE
.vscode/
.idea/

# Operating system
.DS_Store
Thumbs.db

# Logs
*.log
```

Review the ignore rules against your actual folder structure before committing. Do not upload API keys, private images, local databases, or other sensitive files.

---

## 27. Project Documentation

Additional documentation can be maintained inside the `docs/` directory.

### API_DOCUMENTATION.md

Contains:

- Endpoint descriptions.
- HTTP methods.
- Request formats.
- Response structures.
- Validation rules.
- Error codes.

### ARCHITECTURE.md

Contains:

- Application architecture.
- Backend service responsibilities.
- Frontend component structure.
- AI integration workflow.
- Database relationships.
- System diagrams.

### SETUP_GUIDE.md

Contains:

- Development prerequisites.
- Backend installation.
- Frontend installation.
- Environment configuration.
- Database initialization.
- Local execution instructions.

---

## 28. Project Learning Outcomes

Developing this project provides practical experience in several important software and AI engineering areas.

### Artificial Intelligence

- Multimodal AI integration.
- Vision-language model usage.
- Prompt engineering.
- Structured AI generation.
- Context-aware reasoning.
- Visual instruction following.

### Backend Engineering

- FastAPI application development.
- REST API architecture.
- SQLAlchemy ORM.
- Database modeling.
- File upload management.
- Request validation.
- Exception handling.

### Frontend Engineering

- React component architecture.
- API integration.
- State management.
- Responsive interface design.
- File upload interactions.
- Dynamic content rendering.

### Software Engineering

- Modular architecture.
- Separation of concerns.
- Environment configuration.
- Git version control.
- Testing strategies.
- Technical documentation.

---

## 29. Conclusion

AI Visual Instruction Following Engine demonstrates how multimodal artificial intelligence can connect visual information with natural language instructions to generate practical, structured task plans.

By combining image understanding, prompt engineering, task reasoning, and full-stack development, the application provides a foundation for building intelligent systems that can interpret real-world environments and assist users with context-aware guidance.

The project also demonstrates the integration of modern AI APIs with a modular backend, a responsive frontend, and persistent database storage.

Its extensible architecture provides opportunities to explore more advanced capabilities, including object localization, interactive task execution, video understanding, multilingual interaction, and personalized AI planning.

**The central idea is simple: Help AI understand what it sees, understand what the user wants, and explain how to accomplish the task step by step.**

---

## 30. Author

**Vishakha Katmore**

AI/ML Engineer | Generative AI | Full-Stack Development

GitHub: https://github.com/vishakha2121

LinkedIn: https://www.linkedin.com/in/vishakha-katmore-402780278/

---

## 31. Acknowledgements

- Google AI Studio and Gemini API for multimodal AI capabilities.
- FastAPI for modern Python backend development.
- React and Vite for frontend application development.
- SQLAlchemy and SQLite for database management.
- Tailwind CSS for interface styling.
- Open-source developer communities for tools and learning resources.

---

**Project:** AI Visual Instruction Following Engine

**Category:** Generative AI | Multimodal AI | Computer Vision | Full-Stack Development

**Primary Objective:** Image-Grounded Natural Language Instruction Following and Intelligent Task Planning.

**Repository:** https://github.com/vishakha2121/ai-visual-instruction-engine