# ✦ Aria — Human-Friendly AI Chatbot

A warm, beautifully designed AI chatbot powered by Claude (Anthropic). Built with Node.js + Express on the backend and a handcrafted HTML/CSS/JS frontend.

---

## 🚀 Deploy to Render (Step-by-Step)

### Prerequisites
- A free [Render](https://render.com) account
- A free [GitHub](https://github.com) account
- An [Anthropic API key](https://console.anthropic.com)

---

### Step 1 — Get Your Anthropic API Key
1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign up or log in
3. Navigate to **API Keys** → **Create Key**
4. Copy and save the key (you won't see it again!)

---

### Step 2 — Push to GitHub
```bash
# Initialize git in this folder
cd aria-chatbot
git init
git add .
git commit -m "Initial commit: Aria chatbot"

# Create a new repo on github.com (call it aria-chatbot)
# Then connect and push:
git remote add origin https://github.com/YOUR_USERNAME/aria-chatbot.git
git branch -M main
git push -u origin main
```

---

### Step 3 — Deploy on Render
1. Go to [render.com](https://render.com) and log in
2. Click **"New +"** → **"Web Service"**
3. Connect your GitHub account if not already done
4. Select your `aria-chatbot` repository
5. Render will auto-detect settings from `render.yaml`, but verify:
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: Free

---

### Step 4 — Add Your API Key
1. In Render's service settings, go to **"Environment"**
2. Click **"Add Environment Variable"**
3. Set:
   - **Key**: `ANTHROPIC_API_KEY`
   - **Value**: `sk-ant-...` (your key from Step 1)
4. Click **Save**

---

### Step 5 — Deploy!
1. Click **"Create Web Service"**
2. Render will build and deploy automatically (~2 minutes)
3. You'll get a free URL like: `https://aria-chatbot.onrender.com` 🎉

---

## 🏃 Run Locally

```bash
# Install dependencies
npm install

# Create your .env file
cp .env.example .env
# Edit .env and add your ANTHROPIC_API_KEY

# Start the server
npm start

# Open http://localhost:3000
```

---

## 📁 Project Structure

```
aria-chatbot/
├── server.js          # Express server + Anthropic API integration
├── package.json       # Dependencies
├── render.yaml        # Render deployment config
├── .env.example       # Environment variable template
├── .gitignore
└── public/
    └── index.html     # Full chatbot UI (HTML + CSS + JS)
```

---

## ⚙️ Customization

### Change the AI Persona
Edit the `system` prompt in `server.js`:
```javascript
system: `You are a warm, thoughtful, and genuinely helpful AI assistant...`
```

### Change the Bot Name/Appearance
Edit the header section in `public/index.html`:
```html
<div class="header-name">Aria</div>
```

### Change Colors
Edit CSS variables at the top of `index.html`:
```css
:root {
  --amber: #d4821a;     /* accent color */
  --cream: #faf7f2;     /* background */
  --ink: #1a1208;       /* text color */
}
```

---

## ⚠️ Important Notes

- **API costs**: Each conversation uses Anthropic API credits. Monitor usage at [console.anthropic.com](https://console.anthropic.com)
- **Free Render plan**: Services sleep after 15 minutes of inactivity and wake on next request (~30s delay)
- **No rate limiting included**: Consider adding rate limiting for production use
- **Conversation history**: Stored in browser memory only; clears on page refresh

---

## 🔧 Upgrading for Production

For a production deployment, consider:
- Adding rate limiting (`express-rate-limit`)
- Adding authentication
- Persisting conversations in a database
- Upgrading to a paid Render plan for always-on uptime
