Meeting Intelligence Hub
​The Problem
Teams frequently lose hours of productivity reviewing long meeting transcripts to find specific decisions or action items. Traditional text logs are difficult to navigate, making it easy for critical deadlines and speaker sentiments to be overlooked or forgotten.
​The Solution
The Meeting Intelligence Hub is an AI-powered web application that transforms raw transcripts into actionable insights. It features automated decision extraction, a contextual chatbot for cross-meeting queries, and a sentiment analysis dashboard to visualize team alignment and conflict in real-time.
​Tech Stack
​Frontend: React, Tailwind CSS, Lucide React (Icons)
​Backend: Python (FastAPI)
​AI/NLP: OpenAI GPT-4o (Summarization/RAG), TextBlob/VADER (Sentiment)
​Database: Supabase (PostgreSQL & Storage)
​Visuals: Recharts / Chart.js
​Setup Instructions
​Clone the repo: git clone https://github.com/yourusername/meeting-intel-hub.git
​Frontend Setup:
​cd frontend
​npm install
​npm start
​Backend Setup:
​cd backend
​pip install -r requirements.txt
​python main.py
​Environment Variables: Create a .env file with your OPENAI_API_KEY and SUPABASE_URL.
​2. Source Code Architecture
​To ensure your GitHub repository looks "complete" for the judges, I recommend organizing it like this:
/meeting-intelligence-hub
├── /backend          # FastAPI logic & AI Models
├── /frontend         # React components & Tailwind styles
├── /data             # Sample .vtt and .txt transcripts for judges
├── README.md         # The file we drafted above
└── requirements.txt  # Backend dependencies
Video Demo Script (2–3 Minutes)
​Since the guidelines emphasize User Experience over code, here is a winning flow for your 180-second video:
​0:00-0:30 (The Hook): Show the "Dashboard Home." Mention the pain of 1-hour meetings and show the "Upload" button.
​0:30-1:15 (The Core): Drag and drop a .vtt file. Show the "Action Items" table populating automatically with names and deadlines.
​1:15-2:00 (The "Wow" Factor): Open the Speaker Sentiment Dashboard. Click a "Red" (Conflict) segment on the timeline to show the exact transcript snippet where the conflict happened.
​2:00-2:45 (The Chatbot): Type: "Why did we delay the API launch?" and show the AI citing the specific meeting and timestamp.
​2:45-3:00 (Conclusion): Quick shot of the "Export to PDF" feature and a "Thank you" slide.
​4. Hosted Link Tips
​Since a live URL is highly recommended:
​Frontend: Deploy on Vercel or Netlify (they are free and very fast).
​Backend: Use Railway.app or Render to host your FastAPI server.
​Pro Tip: Include "Guest Credentials" in your README so judges don't have to sign up to see the dashboard.
