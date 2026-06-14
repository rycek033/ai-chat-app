# AI ChatBot

AI ChatBot is a Vite + React chat application that lets you talk to OpenAI models from a clean, mobile-friendly interface. It supports multiple chats, chat persistence with `localStorage`, emoji insertion, and a responsive sidebar for switching or deleting conversations.

## Features

- AI chat powered by the OpenAI Chat Completions API
- Multiple chat sessions with unique IDs
- Persistent chat history saved in `localStorage`
- Start screen before entering the chat workspace
- Emoji picker for quick message input
- Message timestamps and typing indicator
- Enter-to-send support
- Mobile-friendly sidebar for chat navigation
- Light/dark neutral styling tuned for the emoji picker UI

## Tech Stack

- React 19
- Vite 8
- emoji-picker-react
- uuid
- ESLint

## Project Structure

```text
ai-chat/
├── public/
├── src/
│   ├── App.jsx
│   ├── index.css
│   ├── main.jsx
│   └── Components/
│       ├── ChatBotApp.jsx
│       ├── ChatBotApp.css
│       ├── ChatBotStart.jsx
│       └── ChatBotStart.css
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## Requirements

- Node.js 18+ recommended
- npm
- An OpenAI API key

## Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project root:

   ```bash
   VITE_API_KEY=your_openai_api_key_here
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open the local Vite URL shown in the terminal.

## Available Scripts

- `npm run dev` - start the Vite development server
- `npm run build` - create a production build
- `npm run preview` - preview the production build locally
- `npm run lint` - run ESLint across the project

## How It Works

### App Flow

- `App.jsx` controls whether the user is on the start screen or inside the chat interface.
- Existing chats are loaded from `localStorage` when the app starts.
- The first saved chat becomes the active chat automatically.

### Chat Management

- `ChatBotApp.jsx` handles message entry, emoji selection, chat creation, chat deletion, and API requests.
- Each chat has its own message array.
- Chat data is stored in `localStorage` so it survives page refreshes.
- A sidebar lists saved chats and can be opened on smaller screens.

### AI Requests

- Messages are sent to `https://api.openai.com/v1/chat/completions`.
- The current model configured in the app is `gpt-5.4-mini`.
- The API key is read from `import.meta.env.VITE_API_KEY`.

## Data Storage

The app uses browser `localStorage` for persistence.

- `chats` stores the full list of chat metadata
- each chat ID stores that chat’s message array

If you want to reset everything, clear site data in the browser or delete the `localStorage` entries for the app.

## UI Notes

- The chat interface is responsive and includes a mobile sidebar toggle.
- The page uses a dark neutral palette to visually match the emoji picker.
- The emoji picker is rendered with `emoji-picker-react` and opens inline above the input area.

## Environment Variables

This project currently expects:

- `VITE_API_KEY` - your OpenAI API key

If the variable is missing, AI responses will fail.

## Troubleshooting

### Blank or broken AI responses

- Check that `VITE_API_KEY` exists and is valid.
- Make sure your OpenAI account has access to the configured model.
- Check the browser console for request errors.

### Chats not saving

- Confirm the browser allows `localStorage`.
- Avoid using private browsing modes that clear storage on reload.

### Emoji picker or layout looks off on mobile

- Clear the browser cache and reload.
- Make sure the latest CSS changes are applied.
- Check for any browser zoom or accessibility scaling that changes the layout.

## Future Improvements

- Add message loading states and API error messages
- Support editing or renaming chats
- Move API calls to a backend for better security
- Add markdown rendering for AI responses
- Add export/import for chat history

## License

No license has been specified for this project yet.
