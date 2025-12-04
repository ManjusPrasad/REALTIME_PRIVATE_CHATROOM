# Real-time Chat App

This is a real-time chat application built with FastAPI and WebSockets. It supports sending text messages, images, and videos, as well as emoji reactions. The frontend is built with HTML, CSS, and JavaScript.

## Features
- Real-time messaging using WebSockets
- Join chat rooms with a username
- Send text messages
- Upload and send images/videos
- Emoji reactions to messages
- Online users list

## Getting Started

### Prerequisites
- Python 3.8+
- pip

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/ManjusPrasad/REALTIME-CHAT-APP.git
   cd REALTIME-CHAT-APP
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Running the App
1. Start the server:
   ```bash
   python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
   ```
2. Open your browser and go to [http://127.0.0.1:8000](http://127.0.0.1:8000)

### Usage
- Enter a room name and username to join a chat room.
- Type a message and click "Send" or press Enter.
- Use the file input to upload and send images or videos.
- Click the emoji button on a message to react with an emoji.

## Project Structure
```
app/
  main.py         # FastAPI backend and WebSocket logic
  schemas.py      # Pydantic models for messages and reactions
static/
  app.js          # Frontend JavaScript
  styles.css      # Frontend CSS
  media/          # Uploaded images and videos
templates/
  index.html      # Main chat UI
requirements.txt  # Python dependencies
```

