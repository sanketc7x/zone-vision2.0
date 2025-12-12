# AI Chatbot Setup Guide

## Overview
Your ZoneVision AI app now includes a powerful Gemini AI chatbot assistant that can help users with building analysis, zoning questions, and general support.

## Features
- **Always Available**: Fixed position in bottom-right corner
- **Professional Design**: Clean, modern chat interface
- **Real-time Responses**: Powered by Google's Gemini AI
- **Context-Aware**: Specialized for building and zoning topics
- **Responsive**: Works on desktop and mobile devices
- **Fallback Mode**: Works even without API key configuration

## Quick Start

### 1. Install Dependencies
```bash
npm install
```

### 2. Get Gemini API Key
1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Click "Create API Key"
3. Copy your API key

### 3. Configure Environment
```bash
# Create environment file
cp .env.example .env

# Add your API key
echo "VITE_GEMINI_API_KEY=your_api_key_here" > .env
```

### 4. Start Development
```bash
npm run dev
```

## How to Use the Chatbot

### Opening the Chat
- Click the chat button in the bottom-right corner
- The chat window will slide up with a professional interface

### Sending Messages
- Type your question in the input field
- Press Enter or click the send button
- Get instant responses from the AI assistant

### Sample Questions to Try
- "What factors affect building fire safety?"
- "How do I assess seismic risk for a building?"
- "What are the key zoning compliance requirements?"
- "Can you explain structural risk assessment?"
- "What should I consider for environmental risk?"

## Technical Details

### Components
- **GeminiChatBot.tsx**: Main chatbot component
- Positioned fixed in bottom-right corner
- Uses Google Generative AI API
- Includes typing indicators and timestamps

### API Integration
- Uses `@google/generative-ai` package
- Model: `gemini-pro`
- Fallback handling for missing API key
- Error handling for network issues

### Customization
You can customize the chatbot by modifying:
- **Styling**: Update Tailwind classes in the component
- **System Prompt**: Modify the AI assistant personality/knowledge
- **Position**: Change fixed positioning in CSS
- **Features**: Add new chat features like file upload, typing status

### Environment Variables
```env
VITE_GEMINI_API_KEY=your_gemini_api_key_here
```

## Troubleshooting

### No API Key Configured
- Chatbot shows helpful setup message
- Users can still interact with UI
- No actual AI responses without valid key

### API Key Issues
- Check API key format
- Ensure API key has proper permissions
- Verify Google AI Studio access

### Network Issues
- Handles connection errors gracefully
- Shows user-friendly error messages
- Retries can be implemented if needed

## Security Notes
- API keys should never be committed to version control
- Use environment variables for production
- Consider API rate limiting for high-traffic sites

## Production Deployment
- Add environment variable to your hosting platform
- Vercel: Add in Project Settings > Environment Variables
- Netlify: Add in Site Settings > Environment Variables
- Other platforms: Check their environment variable documentation

## Support
The chatbot is designed to be robust and user-friendly. Common issues:
1. **No responses**: Check API key configuration
2. **Slow responses**: Normal for first API call (cold start)
3. **UI issues**: Check Tailwind CSS is loading properly

For technical support or customizations, refer to the main README.md file.