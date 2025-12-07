# RetroApp

A nostalgic Windows XP-styled music player built with React, Vite, and Webamp. Features a classic Bliss background, draggable windows, and the iconic Winamp music player.

![RetroApp](https://img.shields.io/badge/RetroApp-XP%20Style-blue?style=for-the-badge)

## ✨ Features

- 🎵 **Webamp Integration** - Always-visible Winamp player in the top-right corner
- 💬 **AI Chatbot** - Mock AI assistant with Windows XP-style error messages
- 📜 **Teleprompter** - Scrolling text display with save functionality
- 🎤 **Lyrics Viewer** - Display song lyrics from database
- 🖱️ **Draggable Windows** - Move windows around just like classic Windows XP
- 💾 **SQLite Database** - Persistent storage for all app data
- 🎨 **XP.CSS Styling** - Authentic Windows XP look and feel

## 🚀 Quick Start

### Prerequisites

- Node.js (v18.x or compatible)
- npm or yarn

### Installation

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Add Your Music**
   
   **IMPORTANT:** Create a `music` folder in the root directory and add your MP3 files:
   ```
   xp-dashboard-final/
   ├── music/           ← PUT YOUR MP3 FILES HERE
   │   ├── song1.mp3
   │   ├── song2.mp3
   │   └── ...
   ├── src/
   ├── server.js
   └── package.json
   ```

3. **Start the Backend Server**
   ```bash
   npm run server
   ```
   The server will run at `http://localhost:3000`

4. **Start the Frontend (in a new terminal)**
   ```bash
   npm run dev
   ```
   The app will run at `http://localhost:5173`

5. **Open Your Browser**
   
   Navigate to `http://localhost:5173` and enjoy your Windows XP dashboard!

## 🎮 Usage

### Desktop Icons

Click on the desktop icons to open windows:
- **AI Chatbot** - Chat with a mock AI that responds with Windows XP error messages
- **Teleprompter** - Write text and auto-scroll it
- **Lyrics** - View song lyrics from the database

### Webamp Player

- The Webamp player loads automatically in the top-right corner
- Drag it around to reposition
- It will load all MP3 files from your `/music` folder
- Play, pause, and control volume just like the classic Winamp!

### Draggable Windows

- Click and drag the title bar to move windows
- Click the X button to close windows
- Windows use authentic Windows XP styling via xp.css

## 🗄️ Database

The app uses SQLite (`dashboard.db`) with the following tables:

### Messages Table
Stores chat messages between user and AI bot:
```sql
CREATE TABLE messages (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  text TEXT NOT NULL,
  sender TEXT NOT NULL,
  timestamp TEXT NOT NULL
);
```

### Teleprompter Table
Stores teleprompter content (single row):
```sql
CREATE TABLE teleprompter (
  id INTEGER PRIMARY KEY,
  content TEXT
);
```

### Lyrics Table
Stores song lyrics:
```sql
CREATE TABLE lyrics (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  song_title TEXT NOT NULL,
  content TEXT NOT NULL
);
```

## 📡 API Endpoints

### Chat Messages
- `GET /api/messages` - Get all chat messages
- `POST /api/messages` - Add a new message
  ```json
  {
    "text": "Hello!",
    "sender": "user",
    "timestamp": "2025-12-06T12:00:00.000Z"
  }
  ```

### Teleprompter
- `GET /api/teleprompter` - Get teleprompter content
- `POST /api/teleprompter` - Update teleprompter content
  ```json
  {
    "content": "Your teleprompter text here"
  }
  ```

### Lyrics
- `GET /api/lyrics` - Get all lyrics
- `POST /api/lyrics` - Add new lyrics
  ```json
  {
    "song_title": "My Song",
    "content": "Verse 1:\nLyrics here..."
  }
  ```

### Music Tracks
- `GET /api/tracks` - Get all MP3 tracks from `/music` folder
  
  Returns Webamp-compatible format:
  ```json
  [
    {
      "metaData": {
        "artist": "Unknown",
        "title": "song_name"
      },
      "url": "http://localhost:3000/music/song_name.mp3",
      "duration": 0
    }
  ]
  ```

## 🛠️ Tech Stack

- **Frontend:**
  - React 18
  - Vite 4
  - Webamp (Winamp player)
  - react-draggable
  - xp.css (Windows XP styling)

- **Backend:**
  - Node.js
  - Express
  - SQLite3
  - CORS enabled

## 📁 Project Structure

```
xp-dashboard-final/
├── src/
│   ├── components/
│   │   ├── ChatWindow.jsx        # AI Chatbot component
│   │   ├── TeleprompterWindow.jsx # Teleprompter component
│   │   └── LyricsWindow.jsx      # Lyrics viewer component
│   ├── App.jsx                    # Main app component
│   ├── App.css                    # Styles
│   └── main.jsx                   # Entry point
├── music/                         # PUT YOUR MP3 FILES HERE
├── server.js                      # Express backend
├── dashboard.db                   # SQLite database (auto-created)
├── package.json
├── vite.config.js
└── index.html
```

## 🎨 Customization

### Change Background
Edit the background URL in `src/App.css`:
```css
.desktop {
  background: url('YOUR_IMAGE_URL') center/cover no-repeat;
}
```

### Add More Desktop Icons
Edit the desktop icons section in `src/App.jsx` to add more icons and windows.

### Modify AI Responses
Edit the `mockAIResponses` array in `src/components/ChatWindow.jsx`:
```javascript
const mockAIResponses = [
  'Your custom response here',
  'Another response',
  // Add more...
];
```

## 🐛 Troubleshooting

### Music not loading?
- Make sure the `/music` folder exists in the root directory
- Check that your MP3 files are valid
- Verify the backend server is running on port 3000

### Windows not dragging?
- Make sure you're clicking on the blue title bar
- Check that react-draggable is installed

### Database errors?
- Delete `dashboard.db` and restart the server to recreate the database
- Check file permissions

### CORS errors?
- Ensure the backend server is running
- Check that CORS is enabled in `server.js`

## 📝 Notes

- **Mock AI:** The chatbot uses mock responses. No OpenAI API key needed!
- **Local Storage:** All data is stored in a local SQLite database
- **Music Folder:** The `/music` folder is created automatically if it doesn't exist
- **Default Content:** Sample lyrics and teleprompter text are added on first run

## 🎯 Future Enhancements

- [ ] Add real OpenAI integration
- [ ] Implement MP3 metadata reading for better track info
- [ ] Add window minimize/maximize functionality
- [ ] Create a start menu
- [ ] Add taskbar with running apps
- [ ] Implement desktop shortcuts

## 📄 License

This project is open source and available for personal use.

---

**Enjoy your music! 🖥️✨**
# skepya.fm
