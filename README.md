# ChatGPT Clone (Node.js)

A simple ChatGPT-like chatbot web application built with Node.js, Express, and a modern JavaScript frontend. It uses the Groq SDK and Tavily API for AI and web search capabilities.

## Features

## Tech Stack Used

- **Backend:** Node.js, Express.js
- **Frontend:** HTML, JavaScript, Tailwind CSS
- **AI Model:** Groq LLM (via groq-sdk)
- **Web Search:** Tavily API (via @tavily/core)
- **Memory:** In-memory conversation context using node-cache
- **Environment Management:** dotenv

## Libraries Used

- [`express`](https://www.npmjs.com/package/express): Web server for API endpoints
- [`cors`](https://www.npmjs.com/package/cors): Enable CORS for frontend-backend communication
- [`dotenv`](https://www.npmjs.com/package/dotenv): Load environment variables from `.env`
- [`groq-sdk`](https://www.npmjs.com/package/groq-sdk): Access Groq LLM for AI chat
- [`@tavily/core`](https://www.npmjs.com/package/@tavily/core): Perform real-time web search
- [`node-cache`](https://www.npmjs.com/package/node-cache): Store conversation history (memory) in RAM

## How Memory (Conversation Context) Works

The chatbot maintains conversation context (memory) for each user session using `node-cache`. Each chat session is identified by a `threadId`. All messages in a session are stored in memory, allowing the AI to respond with context-aware answers. This memory is temporary and will reset if the server restarts.


## Project Structure
```
├── app.js            # CLI chatbot (optional)
├── chatbot.js        # Core chatbot logic (Groq + Tavily)
├── server.js         # Express backend API
├── package.json      # Project dependencies and scripts
├── .env.example      # Example environment variables
├── .gitignore        # Files/folders ignored by git
├── frontend/
│   ├── index.html    # Chat UI
│   └── script.js     # Frontend logic
```

## Getting Started

### 1. Clone the repository
```sh
git clone <repo-url>
cd chatgpt-clone-js
```

### 2. Install dependencies
```sh
npm install
```

### 3. Set up environment variables
Create a `.env` file in the root directory:
```
TAVILY_API_KEY=your_tavily_api_key
GROQ_API_KEY=your_groq_api_key
```
You can use `.env.example` as a template.

### 4. Start the backend server
```sh
node server.js
```
The server will run at [http://localhost:3001](http://localhost:3001)

### 5. Run the frontend
Open `frontend/index.html` in your browser. For best results, use a local web server (e.g. `Live Server` VS Code extension or `npx serve frontend`).

## API Endpoints
- `POST /chat` — Main chat endpoint. Expects `{ message, threadId }` in JSON body.

## Environment Variables
- `TAVILY_API_KEY` — Your Tavily API key (for web search)
- `GROQ_API_KEY` — Your Groq API key (for LLM)

## Development Notes
- All sensitive keys should be kept in `.env` (never commit this file)
- Uses ES modules (`type: module` in package.json)
- Uses `dotenv` to load environment variables

## License
MIT

---

**Author:** prashant


---

## 📚 In-Depth Documentation

### 🏗️ Architecture Overview

**1. Frontend (User Interface):**
	- Located in `frontend/` (`index.html`, `script.js`).
	- Built with HTML, Tailwind CSS, and vanilla JavaScript.
	- Handles user input, displays chat history, and communicates with the backend via HTTP POST requests.

**2. Backend (API Server):**
	- Main entry: `server.js` (Express server)
	- Core logic: `chatbot.js` (handles AI, memory, and web search)
	- Loads environment variables using `dotenv`.
	- Exposes `/chat` endpoint for chat requests.

**3. AI & Tools:**
	- Uses Groq LLM (via `groq-sdk`) for generating responses.
	- Uses Tavily API (via `@tavily/core`) for real-time web search.
	- Maintains conversation memory per user/thread using `node-cache`.

### 🔄 Data Flow

1. **User** types a message in the frontend and clicks "Ask".
2. **Frontend** sends a POST request to `/chat` with `{ message, threadId }`.
3. **Backend** receives the request, updates the conversation memory, and calls the Groq LLM.
4. If the LLM needs real-time info, it triggers a web search via Tavily.
5. **Backend** returns the AI's response to the frontend.
6. **Frontend** displays the response in the chat UI.

### 🧠 Memory (Conversation Context)

- Each chat session is identified by a unique `threadId` (generated in the frontend).
- All messages in a session are stored in memory (RAM) using `node-cache`.
- This allows the AI to provide context-aware, multi-turn conversations.
- Memory is temporary and will reset if the server restarts.

### 🛠️ API Reference

#### `POST /chat`
**Request Body:**
```json
{
	"message": "Your question here",
	"threadId": "unique-session-id"
}
```
**Response:**
```json
{
	"message": "AI's response here"
}
```

### ⚙️ Setup & Customization

1. **API Keys:** Get your Tavily and Groq API keys and add them to `.env`.
2. **Frontend:** Customize `frontend/index.html` and `frontend/script.js` for UI changes.
3. **Backend:** Modify `chatbot.js` to change prompt, memory logic, or add new tools.
4. **Models:** You can change the Groq model in `chatbot.js` (e.g., `llama-3.3-70b-versatile`).

### 🧩 Extending the Project

- Add more tools (APIs) by extending the tools array in `chatbot.js`.
- Integrate authentication for user-specific chat history.
- Use a database (e.g., MongoDB, Redis) for persistent memory.
- Deploy backend to cloud (e.g., Render, Vercel, Heroku).

### 🐞 Troubleshooting

- **API key errors:** Ensure `.env` is set and valid keys are provided.
- **CORS issues:** Make sure backend is running and CORS is enabled.
- **Frontend not working:** Use a local server to serve `index.html` (not just file://).
- **Memory loss:** Memory is in RAM; restart = loss. Use a database for persistence.

---

For questions or contributions, feel free to open an issue or pull request!
