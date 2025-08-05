---

# **NyayGPT: The Agentic AI Legal Co-Pilot (Hackathon Plan)**

## **1. Project Vision & Core Idea**

To build a prototype of "NyayGPT," an AI-powered platform for legal empowerment in India. The goal is to create a functional Minimum Viable Product (MVP) that showcases the core features for a compelling hackathon demo video.

**Tagline:** *Democratizing Justice with Agentic AI.*

---

## **2. Key Features (Hackathon MVP Scope)**

1.  **AI-Based Case Analyzer:** User uploads a legal document (like an FIR); the AI uses RAG to analyze it and answer questions.
2.  **Lawyer Mode vs. Normal Mode:** A UI toggle that changes the AI's response style from simple language to detailed, technical legal language.
3.  **Legal Document Generation:** The chatbot asks questions and then populates pre-made templates for common documents (e.g., RTI, bail application).
4.  **Case Timeline Generation:** The AI generates a typical step-by-step legal procedure timeline based on the user's situation.
5.  **Courtroom Mode:** A role-playing simulation where the AI acts as an opposing counsel for cross-examination practice.
6.  **(Simplified Features):**
    *   **"Duolingo" Updates:** Implemented as static "Did you know?" cards in the UI.
    *   **Anonymous Advice:** All interactions are anonymous by default, with a clear disclaimer.

---

## **3. Tech Stack for Rapid Prototyping**

| Layer | Technology | Why it's chosen for a hackathon |
| :--- | :--- | :--- |
| **Frontend** | **Next.js** or **React** with **Tailwind CSS** | Enables the creation of a modern, responsive user interface with pre-built components to accelerate development. |
| **Backend** | **Python** with **FastAPI** | A high-performance, easy-to-learn framework for building APIs with Python, ideal for handling requests from the frontend. |
| **AI/LLM Integration** | **OpenAI API (GPT-4 or GPT-3.5-turbo)** | The most straightforward way to integrate powerful language model capabilities into your application without training your own model. |
| **AI Framework** | **LangChain** or **LlamaIndex** | These frameworks simplify the process of building applications with large language models, particularly for RAG. |
| **Vector Database** | **Chroma DB** or **FAISS** (running locally) | Lightweight and can be run in memory for a prototype, making them easy to set up for the case analyzer feature. |
| **Authentication** | **Clerk** or **NextAuth.js** | Provides a quick and secure way to add user authentication. |

---

## **4. Project & Folder Structure**

```
nyay-gpt/
├── frontend/             # Next.js/React App
│   ├── app/
│   │   ├── (components)/ # Reusable UI components (ChatWindow, FileUpload)
│   │   └── page.js       # Main application page
│   ├── public/
│   └── package.json
├── backend/              # FastAPI App
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py       # FastAPI app instance and routers
│   │   ├── services/     # Core logic
│   │   │   └── ai_core.py  # All AI functions and prompts
│   │   └── utils/        # Utility functions (e.g., PDF text extraction)
│   ├── requirements.txt
│   └── .env              # Store API keys
├── scripts/              # Helper scripts (e.g., data prep)
└── docker-compose.yml    # Single command to run the whole stack
```

---

## **5. Team Roles & Task Division (4 People)**

| Developer | Role | Primary Ownership | Key Responsibilities |
| :--- | :--- | :--- | :--- |
| **Developer 1 (AI)** | **AI Architect** | `backend/app/services/ai_core.py` | - Craft all prompts for the OpenAI API.<br>- Implement RAG logic for the document analyzer.<br>- Develop Python functions for each AI feature (timeline, courtroom mode).<br>- Define the data structure for AI inputs/outputs. |
| **Developer 2 (Full-Stack)** | **Backend Lead** | `/backend` folder | - Build the FastAPI server.<br>- Define and create all API endpoints.<br>- Integrate the AI Architect's functions into the API.<br>- Handle business logic (e.g., switching prompts for modes). |
| **Developer 3 (Full-Stack)**| **Frontend Lead** | `/frontend` folder | - Build the entire Next.js/React UI.<br>- Create all UI components (chat, file upload, toggles).<br>- Make API calls to the backend and display results.<br>- Manage the overall user experience. |
| **Developer 4 (Full-Stack)** | **Integration & Utility Lead** | Project Root, `/scripts` | - Set up the GitHub repo and initial project structure.<br>- **Crucially:** Create the `docker-compose.yml` file.<br>- Manage user authentication integration.<br>- Prepare sample legal PDFs for testing. |

---

## **6. Hackathon Execution Plan**

### **Phase 1: Foundation & API Contract (First 2 Hours)**

*   **1. All-Hands Meeting (30 mins):**
    *   **Goal:** Define the **API Contract**. Agree on the exact JSON structure for every API request and response. This is the most important step to prevent delays.
*   **2. Parallel Setup:**
    *   **Integration Lead:** Creates GitHub repo, folder structure, and `docker-compose.yml`. Pushes to repo.
    *   **Backend Lead:** Initializes FastAPI and creates mock API endpoints that return hardcoded data according to the API contract.
    *   **Frontend Lead:** Initializes Next.js and builds the basic UI layout to connect to the mock backend.
    *   **AI Architect:** Verifies OpenAI API access with a simple "Hello World" function.

### **Phase 2: Core Development (The Bulk of the Hackathon)**

*   **AI Architect:** Implements the core AI logic in `ai_core.py`. Focuses on RAG, prompt engineering, and timeline generation functions.
*   **Backend Lead:** Replaces the mock API logic with actual calls to the AI Architect's functions. Implements file upload handling.
*   **Frontend Lead:** Builds out all interactive UI components and connects them to the live backend endpoints. Manages state and data display.
*   **Integration Lead:** Integrates user authentication and prepares testing assets. Acts as a "floater" to help debug integration issues.

### **Phase 3: Integration & Demo Prep (Final Hours)**

*   Conduct end-to-end testing of the primary user flow (upload -> analyze -> chat).
*   If any feature is buggy, hardcode its output for the demo video. A smooth, simulated demo is better than a broken one.
*   Record the demo video.

---

I hope this comprehensive text version is much more useful. Please let me know if you need any section elaborated further
