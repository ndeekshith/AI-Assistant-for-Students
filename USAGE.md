   # 🎓 AI Virtual Assistant - Usage Guide

## 🚀 Quick Start

### 1. Start the Application
```bash
python start.py
```

### 2. Open Your Browser
Navigate to: **http://localhost:5000**

## 🎯 Features Available

### ✅ **Working Features:**
- **Text Chat**: Type questions and get responses
- **Knowledge Graph**: Search educational content
- **Learning Analytics**: Track your progress
- **Web Interface**: Modern, responsive design

### ⚠️ **Limited Features:**
- **Voice Input**: Available but requires microphone setup
- **Voice Output**: Text-to-speech may have issues
- **Gemini AI**: Requires Google API key for full functionality

## 💬 How to Use

### Text Chat
1. Type your question in the chat input box
2. Press Enter or click "Send"
3. Get an intelligent response from the assistant

### Knowledge Search
1. Use the search box in the sidebar
2. Search for topics like "photosynthesis", "AI", "Einstein"
3. Get relevant information from the knowledge base

### Example Questions to Try:
- "What is photosynthesis?"
- "How do neural networks work?"
- "Tell me about Albert Einstein"
- "What is artificial intelligence?"
- "Explain cellular respiration"

## 🔧 Troubleshooting

### If the app doesn't start:
1. Check if all dependencies are installed:
   ```bash
   pip install -r requirements.txt
   ```

2. Try running with CPU only:
   ```bash
   export CUDA_VISIBLE_DEVICES=''
   python start.py
   ```

3. Check for error messages in the terminal

### If voice features don't work:
1. Make sure your microphone is connected and working
2. Check browser permissions for microphone access
3. Try refreshing the page

### If responses are limited:
1. Get a Google API key for Gemini features:
   - Go to: https://makersuite.google.com/app/apikey
   - Create a new API key
   - Set it as environment variable: `export GOOGLE_API_KEY="your_key"`

## 📊 Understanding the Interface

### Main Chat Area
- **Left side**: Chat messages between you and the assistant
- **Right side**: Analytics and search features

### Sidebar Features
- **Session Analytics**: Shows your interaction count and session duration
- **Knowledge Search**: Search the educational database
- **Topics Discussed**: Shows what subjects you've been learning about

### Message Types
- **User messages**: Your questions (blue bubbles)
- **Assistant messages**: AI responses (white bubbles)
- **Error messages**: Red boxes for any issues

## 🎓 Learning Tips

1. **Ask follow-up questions**: The assistant remembers your conversation
2. **Be specific**: Detailed questions get better answers
3. **Use the search**: Find specific topics in the knowledge base
4. **Check analytics**: See your learning progress

## 🔄 Restarting the Application

To stop the application:
- Press `Ctrl+C` in the terminal

To restart:
- Run `python start.py` again

## 📝 Notes

- The application runs on your local machine
- No data is sent to external servers (except for Gemini API if configured)
- All conversations are stored locally
- The knowledge base includes biology, physics, computer science, and history content

## 🆘 Need Help?

If you encounter issues:
1. Check the terminal for error messages
2. Try the troubleshooting steps above
3. Restart the application
4. Check that all files are in the correct locations

---

**Enjoy learning with your AI Virtual Assistant! 🎓✨**

