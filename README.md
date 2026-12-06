<div align="center"><img src="https://capsule-render.vercel.app/api?type=venom&height=230&color=0:07111f,35:102a43,70:1d4ed8,100:7c3aed&text=NESTORA&fontColor=ffffff&fontSize=62&fontAlignY=40&desc=AI-Powered%20Property%20Rental%20Platform&descAlignY=62&descSize=18&animation=fadeIn" width="100%" alt="Nestora banner"/>Find the right place. Let an agent do the searching.
<p>
  <a href="https://nestora-property-rental-1.onrender.com"><img src="https://img.shields.io/badge/🌐_Live_Demo-Visit_Nestora-2563EB?style=for-the-badge" alt="Live Demo"/></a>
  <a href="https://github.com/AnushkaBharti2/-Nestora-property-rental"><img src="https://img.shields.io/badge/💻_Source_Code-GitHub-181717?style=for-the-badge&logo=github" alt="Source Code"/></a>
</p><p>
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?style=flat&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/Node.js-Runtime-339933?style=flat&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Express-Backend-000000?style=flat&logo=express&logoColor=white" alt="Express"/>
  <img src="https://img.shields.io/badge/MongoDB-Database-47A248?style=flat&logo=mongodb&logoColor=white" alt="MongoDB"/>
  <img src="https://img.shields.io/badge/Google_Gemini-Agent_AI-8E75B2?style=flat&logo=googlegemini&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/Socket.IO-Realtime-010101?style=flat&logo=socketdotio&logoColor=white" alt="Socket.IO"/>
</p><p>
  <b>Goal-driven AI · Tool selection · Multi-step execution · Availability verification · Adaptive recommendations</b>

</p></div>🏡 Project Overview

Nestora is a full-stack property rental platform enhanced with an Agentic AI Rental Assistant. It helps users explore rental properties and turns natural-language rental requirements into a structured, multi-step property search.

Instead of behaving like a conventional chatbot that only responds with generated text, the Nestora Agent works toward a user-defined rental goal. It interprets constraints, selects relevant tools, searches property inventory, retrieves details, checks availability, ranks matching options, and adapts when a preferred property is unavailable.

The application combines a MERN-based web platform with an AI agent workflow powered by Google Gemini and backend tools.

🔗 Quick Links

Resource	Link<a href="https://nestora-property-rental-1.onrender.com" target="_blank">
  <img src="https://img.shields.io/badge/🌐_Live_Demo-Visit_Nestora-2563EB?style=for-the-badge" alt="Live Demo"/>
</a>
💻<a href="https://github.com/AnushkaBharti2/-Nestora-property-rental" target="_blank">
  <img src="https://img.shields.io/badge/💻_Source_Code-View_on_GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source Code"/>
</a>


🌟 What Makes Nestora Stand Out?
Most rental search experiences require users to manually repeat filters and compare listings. Nestora explores a more intelligent interaction model: users describe what they need, and an agent coordinates the steps required to find a suitable option.
Capability	What it does
🎯 Goal understanding	Interprets natural-language rental requirements
🧩 Constraint extraction	Identifies budget, location, configuration, furnishing and parking needs
🔧 Dynamic tool selection	Chooses which backend actions are needed for the request
🔍 Property discovery	Searches available property inventory
📄 Context retrieval	Retrieves details for candidate properties
✅ Availability verification	Checks whether a candidate is available
🏆 Candidate ranking	Evaluates and ranks properties against user constraints
❤️ Shortlisting	Adds a selected property to the user's shortlist
🔁 Adaptive replanning	Re-evaluates alternatives when a preferred property is unavailable
💬 Explainable results	Returns a recommendation with reasons behind the selection


🤖 Agentic AI Rental Assistant

🧠 From chatbot responses to goal-driven execution
A conventional chatbot primarily generates a response. The Nestora Agent follows an execution-oriented workflow:
```mermaid
flowchart TD
    A(["User describes rental goal"]) --> B["Understand intent and constraints"]
    B --> C["Create an execution plan"]
    C --> D{"Choose required tools"}
    D --> E["Search property inventory"]
    E --> F["Retrieve property details"]
    F --> G["Check availability"]
    G --> H["Rank matching properties"]
    H --> I{"Suitable property available?"}
    I -->|Yes| J["Prepare recommendation"]
    I -->|No| K["Re-evaluate candidates"]
    K --> D
    J --> L["Explain recommendation"]
    L --> M(["Return result to user"])

    classDef input fill:#172554,stroke:#60a5fa,color:#fff,stroke-width:2px;
    classDef agent fill:#312e81,stroke:#a78bfa,color:#fff;
    classDef tools fill:#164e63,stroke:#22d3ee,color:#fff;
    classDef decision fill:#713f12,stroke:#fbbf24,color:#fff;
    classDef output fill:#064e3b,stroke:#34d399,color:#fff;
    class A input;
    class B,C agent;
    class D,E,F,G,H,K tools;
    class I decision;
    class J,L,M output;
```
🔄 Agent execution cycle

1. Goal understanding — extracts the user's rental intent and requirements.
2. Planning — determines which actions are needed to satisfy the request.
3. Tool selection — selects the relevant property-search and verification tools.
4. Execution — calls tools and gathers intermediate results.
5. Evaluation — compares candidate properties against the user's constraints.
6. Adaptation — revises the candidate selection when availability or constraints change.
7. Recommendation — returns a suitable result with an explanation.
🧪 Example: A Realistic Rental Request

👤 User goal

Find me a furnished 1BHK in Bangalore under ₹25,000 near Electronic City with parking.

⚙️ How the agent processes it
Step	Agent action	Extracted / returned information
01	Goal understanding	Bangalore, Electronic City, 1BHK
02	Constraint extraction	Budget ≤ ₹25,000/month
03	Preference extraction	Furnished, parking required
04	Property search	Retrieve matching candidates
05	Detail retrieval	Inspect candidate property information
06	Availability check	Verify candidate availability
07	Ranking	Compare candidates against requirements
08	Recommendation	Present the strongest available match and reasoning


🧩 Structured goal representation
{
  "location": "Electronic City, Bangalore",
  "configuration": "1BHK",
  "maxBudget": 25000,
  "budgetPeriod": "monthly",
  "furnishing": "furnished",
  "parkingRequired": true
}
Illustrative request and structured representation for explaining the workflow; not a claim of a live search result.

🔁 Adaptive Agent Behavior

A useful agent should not stop when its first choice fails.

Nestora demonstrates an adaptive workflow: when a highly ranked property is unavailable, the agent can reconsider the remaining candidates, verify another option, and return an updated recommendation.
```mermaid
flowchart TD
    A["Rank candidate properties"] --> B["Select highest-ranked candidate"]
    B --> C["Check availability"]
    C --> D{"Available?"}
    D -->|Yes| E["Recommend candidate"]
    D -->|No| F["Remove / deprioritize unavailable option"]
    F --> G["Re-evaluate remaining candidates"]
    G --> H{"Alternative candidate exists?"}
    H -->|Yes| B
    H -->|No| I["Explain no suitable available match"]
    E --> J(["Updated result"])
    I --> J

    classDef process fill:#1e293b,stroke:#38bdf8,color:#fff;
    classDef decision fill:#713f12,stroke:#fbbf24,color:#fff;
    classDef success fill:#064e3b,stroke:#34d399,color:#fff;
    class A,B,C,F,G process;
    class D,H decision;
    class E,I,J success;
```
This makes the workflow goal-oriented, multi-step, and adaptive, rather than a single prompt followed by a static text response.

🧰 Agent Tooling

The agent interacts with the application through purpose-specific backend tools.
Tool	Responsibility
search_properties	Searches properties using the user's constraints
get_property_details	Retrieves detailed information about a selected property
check_availability	Verifies whether a property is available
rank_properties	Scores and ranks candidate properties
shortlist_property	Adds a selected property to the user's shortlist


Tool execution model
```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Agent as Nestora Agent
    participant Search as Property Search Tool
    participant Details as Property Details Tool
    participant Availability as Availability Tool
    participant Rank as Ranking Tool

    User->>Agent: Describe rental requirements
    Agent->>Agent: Interpret goal and plan actions
    Agent->>Search: search_properties(constraints)
    Search-->>Agent: Candidate properties
    Agent->>Details: get_property_details(propertyId)
    Details-->>Agent: Property information
    Agent->>Availability: check_availability(propertyId)
    Availability-->>Agent: Availability result
    Agent->>Rank: rank_properties(candidates, constraints)
    Rank-->>Agent: Ranked candidates
    Agent->>Agent: Evaluate and adapt if required
    Agent-->>User: Explainable recommendation
```
🏗️ System Architecture

Nestora separates the user-facing rental experience, application APIs, data layer, and agent workflow.
```mermaid
flowchart TB
    USER(["Renter / Property Seeker"])

    subgraph FRONTEND["Frontend Layer"]
        UI["React Application"]
        PAGES["Pages & Components"]
        STATE["Context / Client State"]
    end

    subgraph BACKEND["Backend Layer"]
        API["Node.js + Express"]
        AUTH["Authentication & Authorization"]
        LISTINGS["Property Listing Services"]
        AGENT["Agent Orchestration"]
        SOCKET["Socket.IO"]
    end

    subgraph AGENT_LAYER["Agentic AI Layer"]
        GEMINI["Google Gemini"]
        PLANNER["Goal Interpretation & Planning"]
        TOOLS["Agent Tool Registry"]
        RANK["Candidate Ranking"]
        VERIFY["Availability Verification"]
    end

    subgraph DATA["Data & Media Layer"]
        DB[("MongoDB / Mongoose")]
        CLOUD["Cloudinary"]
        SESSION["Session / Agent State"]
    end

    USER <--> UI
    UI --> PAGES
    PAGES --> STATE
    UI <-->|"HTTP / API"| API
    UI <-->|"Realtime events"| SOCKET
    API --> AUTH
    API --> LISTINGS
    API --> AGENT
    LISTINGS <--> DB
    LISTINGS --> CLOUD
    AGENT <--> GEMINI
    GEMINI --> PLANNER
    PLANNER --> TOOLS
    TOOLS --> LISTINGS
    TOOLS --> VERIFY
    TOOLS --> RANK
    AGENT <--> SESSION
    SOCKET <--> API

    classDef user fill:#172554,stroke:#60a5fa,color:#fff;
    classDef frontend fill:#164e63,stroke:#22d3ee,color:#fff;
    classDef backend fill:#312e81,stroke:#a78bfa,color:#fff;
    classDef agent fill:#713f12,stroke:#fbbf24,color:#fff;
    classDef data fill:#064e3b,stroke:#34d399,color:#fff;
    class USER user;
    class UI,PAGES,STATE frontend;
    class API,AUTH,LISTINGS,AGENT,SOCKET backend;
    class GEMINI,PLANNER,TOOLS,RANK,VERIFY agent;
    class DB,CLOUD,SESSION data;
```
🧱 Core engineering concepts

- Full-stack client-server architecture
- REST API integration
- Modular backend responsibilities
- Agent orchestration and tool-based execution
- Persistent property data with MongoDB / Mongoose
- Authentication and role-aware workflows
- Real-time communication using Socket.IO
- Cloud-based media handling through Cloudinary

🖥️ Application Screenshots

🏠 Home Page
<img src="home.png" alt="Nestora home page" width="100%"/>🏘️ Property Details
<img src="property-details.png" alt="Nestora property details page" width="100%"/>🤖 AI Rental Assistant
<img src="chat%20assistant.png" alt="Nestora AI assistant chat" width="100%"/>🔐 Login Page
<img src="login.png" alt="Nestora login page" width="100%"/>🛠️ Technology Stack
<div align="center">Frontend
<img src="https://skillicons.dev/icons?i=react,vite,tailwind,js,html,css" alt="React Vite Tailwind JavaScript HTML CSS"/>Backend & Database
<img src="https://skillicons.dev/icons?i=nodejs,express,mongodb" alt="Node.js Express MongoDB"/>AI & Integrations
<img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini"/>
<img src="https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white" alt="Socket.IO"/>
<img src="https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white" alt="Cloudinary"/></div>Layer	Technologies
Frontend	React, Vite, Tailwind CSS
Backend	Node.js, Express.js
Database	MongoDB, Mongoose
Agentic AI	Google Gemini, tool/function-based agent workflow
Agent state	Session-based agent state
Authentication	JWT
Real-time communication	Socket.IO
Media management	Cloudinary


Data-layer note: The original rental platform uses MongoDB/Mongoose. The agent demonstration also uses a self-contained property inventory for its demonstration workflow.

📂 Project Structure

Nestora/
│
├── server/
│   ├── config/          # Application and service configuration
│   ├── models/          # Database models
│   ├── routes/          # API route definitions
│   ├── middleware/      # Request middleware
│   ├── controllers/     # Request handling and business logic
│   ├── socket/          # Socket.IO communication
│   └── server.js        # Backend entry point
│
├── client/
│   ├── src/
│   │   ├── components/  # Reusable UI components
│   │   ├── pages/       # Application pages
│   │   ├── context/     # Shared application state
│   │   ├── hooks/       # Custom React hooks
│   │   ├── utils/       # Utility functions
│   │   └── App.jsx
│   └── package.json
│
├── .env.example
├── .gitignore
└── README.md

⚙️ Getting Started

📋 Prerequisites
Make sure the following tools are installed:
- Node.js (v14 or above; a currently supported LTS release is recommended)
- npm
- MongoDB local installation or MongoDB Atlas account
- Google Gemini API credentials for the AI assistant integration
1️⃣ Clone the repository
git clone https://github.com/AnushkaBharti2/-Nestora-property-rental.git
cd -Nestora-property-rental
2️⃣ Install backend dependencies
cd server
npm install
3️⃣ Install frontend dependencies
Open another terminal from the project root:
cd client
npm install
4️⃣ Configure environment variables
Create a .env file inside the server directory. Use the project's .env.example as the reference and configure the values required by your local setup.

Example configuration:
PORT=5000
MONGODB_URI=your-mongodb-uri
JWT_SECRET=your-secret-key
JWT_EXPIRE=7d

CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret

CLIENT_URL=http://localhost:5173
Add the Gemini credential using the exact variable name expected by the backend implementation. Never commit real API keys, database credentials, JWT secrets, or private environment files.
5️⃣ Run the backend
cd server
npm run dev
6️⃣ Run the frontend
cd client
npm run dev
Open the local frontend URL shown by Vite, typically:
http://localhost:5173

🔐 Security Considerations

- Keep .env files out of version control.
- Use strong, unique JWT secrets.
- Restrict CORS to trusted frontend origins in production.
- Validate and sanitize user-provided data.
- Protect privileged listing and account operations with authorization checks.
- Keep third-party API credentials on the server side.
- Use HTTPS in production.

🎯 Engineering Highlights

Engineering area	What this project demonstrates
Agentic AI	Goal-driven, multi-step task execution
Tool orchestration	Selecting and invoking purpose-specific backend tools
Adaptive systems	Replanning when a property is unavailable
Explainability	Showing actions, results and recommendation reasoning
Full-stack development	React client with Node.js / Express backend
Data management	MongoDB-backed property platform
API design	Separating application operations into backend routes
Real-time systems	Socket.IO integration
Third-party integration	Gemini and Cloudinary


🗺️ Future Enhancements

Potential areas for further development:
- [ ] More advanced multi-constraint ranking and personalization
- [ ] Richer property comparison experience
- [ ] Improved agent execution traces and observability
- [ ] Expanded booking lifecycle and status management
- [ ] Payment gateway integration
- [ ] Property reviews and ratings
- [ ] Map-based property discovery
- [ ] More comprehensive automated tests
- [ ] Improved deployment and monitoring workflows

🤝 Contributing

Suggestions, bug reports, and improvements are welcome.
1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Commit with a descriptive message.
5. Open a Pull Request.
git checkout -b feature/your-feature
git add .
git commit -m "Add: describe your change"
git push origin feature/your-feature

👩‍💻 Author
Anushka Bharti

B.Tech Computer Science & Engineering (AI & ML)
- GitHub: @AnushkaBharti2
- Project: Nestora — Source Code
- Live Application: Try Nestora
<div align="center">🏡 Nestora
Smarter property discovery through goal-driven AI.

<a href="https://nestora-property-rental-1.onrender.com"><img src="https://img.shields.io/badge/Explore_Live_Demo-2563EB?style=for-the-badge" alt="Explore Live Demo"/></a>
<a href="https://github.com/AnushkaBharti2/-Nestora-property-rental"><img src="https://img.shields.io/badge/Explore_Source_Code-181717?style=for-the-badge&logo=github" alt="Explore Source Code"/></a>
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:1d4ed8,100:07111f&height=110&section=footer" width="100%" alt="Footer"/></div>

License

