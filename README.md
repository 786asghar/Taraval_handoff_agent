🧳 AI Travel Designer Agent
An AI-powered multi-agent travel assistant built with Chainlit, OpenAI Agent SDK, and Gemini API.
This app helps users plan trips, book travel, and explore destinations through intelligent task delegation between specialized agents.

🚀 Features
Destination Finder – Suggests travel destinations based on preferences.

Booking Manager – Handles flight, hotel, and car booking queries.

Explore Guide – Recommends attractions, restaurants, and experiences.

Triage Agent – Routes queries to the correct specialized agent(s).

Multi-step Agent Collaboration – Agents hand off tasks between each other when needed.

📂 Project Structure
.
├── main.py            # Entry point for the Chainlit app
├── agents.py          # Agent, Runner, Tools, and model definitions
├── .env               # Environment variables (API keys)
├── requirements.txt   # Python dependencies
└── README.md          # Project documentation
⚙️ Installation
1️⃣ Clone the repository

git clone https://github.com/yourusername/ai-travel-designer.git
cd ai-travel-designer
2️⃣ Create a virtual environment

python -m venv venv
source venv/bin/activate   # On Mac/Linux
venv\Scripts\activate      # On Windows
3️⃣ Install dependencies

pip install -r requirements.txt
4️⃣ Set up environment variables
Create a .env file in the root directory:

GEMINI_API_KEY=your_gemini_api_key
▶️ Usage
Run the Chainlit app:

chainlit run main.py
Open the app in your browser at http://localhost:8000 and start chatting with the AI Travel Designer Agent.

🤖 Agent Workflow
User asks a travel-related question.

Triage Agent decides which specialized agent(s) to call:

destination_agent → Find suitable travel destinations.

booking_agent → Handle travel booking queries.

explore_agent → Suggest attractions & activities.

Agents may handoff tasks between each other to complete multi-step queries.

Final answer is sent to the user.

📦 Dependencies
Chainlit – Chat UI framework for LLM apps

OpenAI Agent SDK – Multi-agent orchestration

Google Gemini API – LLM for reasoning & generation

python-dotenv – Load .env variables

📝 Example Prompt
User: "Plan me a 5-day trip to Tokyo, including flights and local attractions."

AI Travel Designer Agent Workflow:

Destination Agent confirms Tokyo as the travel location.

Booking Agent fetches available flight and hotel options.

Explore Agent suggests a 5-day itinerary with activities and food recommendations.

Response is sent back in a single organized travel plan.

🛠 Future Improvements
Add real-time flight/hotel API integrations

Save user travel history

Add multi-language support

Support budget-based trip planning