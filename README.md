CallPilot – AI Voice Receptionist
CallPilot is an AI-powered voice receptionist that handles appointment booking, rescheduling, and cancellation through natural conversation.
It maintains session memory across page refreshes and persists all interactions in a MySQL database.

What CallPilot Does
	i. Book appointments using natural language
	ii. Reschedule existing appointments with confirmation
	iii. Cancel appointments securely
	iv. Remember conversations across browser refreshes
	v. Persist chat history and appointments in MySQL
	vi. Provide voice responses using AI text-to-speech

Key Features
	1. Conversational AI – Users interact naturally, no forms required
	2. Session Persistence – Conversations survive page refreshes using session IDs
	3. Database-Backed Memory – All chats and appointments stored in MySQL
	4. Appointment Lifecycle Management – Book, reschedule, cancel
	5. Voice Output – AI responses are spoken aloud
	6. Confirmation Safety – Rescheduling requires user confirmation

Tech Stack
	- Frontend: Streamlit
	- Backend: Python
	- Database: MySQL
	- AI / LLM: Gemini (or OpenAI compatible)
	- Text-to-Speech: ElevenLabs
	- Session Management: URL-based session IDs
	- Database Access: MySQL Connector with connection pooling
