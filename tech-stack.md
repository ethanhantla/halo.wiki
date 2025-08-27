Frontend (What the user sees)-ethan
	•	Next.js → This is like the “builder” for your website’s pages and dashboard. It decides what shows up when you visit your site.
	•	Tailwind CSS → Think of this as the “style kit.” It makes the dashboard look clean (colors, spacing, fonts).
	•	ShadCN/UI or Material UI → Pre-made buttons, tables, and cards so you don’t have to design everything from scratch.


Backend (What runs behind the scenes)-jack L jack P
	•	Node.js → The engine that runs all your server code. Like the battery that powers the backend.
	•	Next.js API routes / Express → The “messengers.” They take info from the user (like a call transcript) and send it to the database, or fetch info to show on the dashboard.
	•	Database (Postgres or SQLite) → The “filing cabinet.” This is where transcripts, summaries, and call details get stored so you don’t lose them.

⸻

AI Layer (The brain)- ethan
	•	Speech-to-Text (Whisper or Deepgram) → Turns phone call audio into written words.
	•	GPT (OpenAI API) → Reads the words and figures out how the “receptionist” should respond.
	•	Keyword detection → A simple “if-this-then-that” check. If the caller says “emergency,” the system triggers an alert.



Telephony (The phone system)- jack L subject to change
	•	Twilio → Acts like the phone company. It answers calls, connects audio to the AI, and sends responses back to the caller.


                                      tips-


Deployment (How it gets online)
	•	Vercel → The web host. It’s where your website/dashboard lives so anyone with the link can see it.
	•	Supabase / Railway / Neon → Online services that host your “filing cabinet” (database) so it’s available 24/7.
	•	GitHub → The shared workspace where all your code lives, and where your team collaborates.