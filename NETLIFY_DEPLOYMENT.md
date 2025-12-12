# Netlify Deployment Guide - ZoneVision AI

## 🚀 Quick Deploy to Netlify

Your ZoneVision AI app with Gemini chatbot is ready for deployment! Follow these steps:

### Method 1: Direct Upload (Recommended for quick start)

1. **Build the project locally**:
   ```bash
   npm install
   npm run build
   ```

2. **Deploy to Netlify**:
   - Go to [Netlify](https://netlify.com)
   - Drag and drop the `dist` folder to deploy
   - Your app will be live instantly!

### Method 2: GitHub Integration (Recommended for ongoing development)

1. **Push to GitHub**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit - ZoneVision AI with Gemini Chatbot"
   git remote add origin https://github.com/yourusername/zonevision-ai.git
   git push -u origin main
   ```

2. **Connect to Netlify**:
   - Go to [Netlify](https://netlify.com)
   - Click "New site from Git"
   - Connect your GitHub repository
   - Set build command: `npm run build`
   - Set publish directory: `dist`

## ⚙️ Environment Variables for Netlify

### Add Gemini API Key to Netlify

1. **In Netlify Dashboard**:
   - Go to Site Settings > Environment Variables
   - Add new variable:
     - **Key**: `VITE_GEMINI_API_KEY`
     - **Value**: `AIzaSyAaT_nk_45mZWCvICoZMumK80BGcx4VqPU`

2. **Or via Netlify CLI**:
   ```bash
   npm install -g netlify-cli
   netlify login
   netlify env:set VITE_GEMINI_API_KEY AIzaSyAaT_nk_45mZWCvICoZMumK80BGcx4VqPU
   ```

## 📁 Project Structure for Deployment

Make sure your project includes these key files:

```
zonevision-ai/
├── dist/                    # Built files (created by npm run build)
├── src/
│   ├── components/
│   │   └── GeminiChatBot.tsx  # AI Chatbot
│   ├── App.tsx
│   └── main.tsx
├── package.json
├── vite.config.ts
├── .env                     # Contains your API key
└── netlify.toml             # Netlify configuration
```

## 🔧 Netlify Configuration

Create a `netlify.toml` file in your project root:

```toml
[build]
  command = "npm run build"
  publish = "dist"

[build.environment]
  NODE_VERSION = "18"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[build.processing]
  skip_processing = false

[build.processing.css]
  bundle = true
  minify = true

[build.processing.js]
  bundle = true
  minify = true

[build.processing.html]
  pretty_urls = true
```

## 🎯 Post-Deployment Checklist

After deploying, verify:

- [ ] Main app loads correctly
- [ ] Gemini chatbot button appears in bottom-right
- [ ] Chatbot opens when clicked
- [ ] AI responds to messages (API key working)
- [ ] App is responsive on mobile
- [ ] All navigation works
- [ ] No console errors

## 🔍 Testing Your Deployment

1. **Open your Netlify URL**
2. **Click the chat button** (bottom-right corner)
3. **Send a test message**:
   - "Hello, can you help with building analysis?"
   - "What are the key zoning compliance factors?"
4. **Verify AI response** appears

## 🚨 Troubleshooting

### Chatbot Not Working
- Check Environment Variables in Netlify dashboard
- Verify API key is correct and active
- Check browser console for errors
- Ensure `VITE_GEMINI_API_KEY` is set (not just API_KEY)

### Build Fails
- Check Node.js version (use 18+)
- Verify all dependencies in package.json
- Clear cache: `rm -rf node_modules package-lock.json && npm install`

### App Not Loading
- Check publish directory is set to `dist`
- Verify build command is `npm run build`
- Check Netlify deploy logs for errors

## 📊 Performance Optimization

For production, consider:

- **Enable Netlify Analytics**: Track user interactions with chatbot
- **Set up Custom Domain**: Use your own domain name
- **Enable HTTPS**: Already included with Netlify
- **Configure Caching**: Static assets cached automatically

## 🎉 Success!

Once deployed, your ZoneVision AI app will be live with:
- ✅ Professional building risk analysis interface
- ✅ Gemini AI chatbot assistant
- ✅ Responsive design for all devices
- ✅ Production-ready performance
- ✅ Secure HTTPS hosting

Your AI-powered building analysis platform is ready for users! 🚀