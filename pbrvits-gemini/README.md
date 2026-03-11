# PBRVITS AI Chatbot — Google Gemini Version

## 📁 Project Structure
```
pbrvits-chatbot/
├── server.js        ← Backend (Node.js) — keeps API key safe
├── package.json     ← Dependencies
└── public/
    └── index.html   ← Frontend chatbot UI
```

---

## 🚀 Deploy to Render.com (Free) — Step by Step

### Step 1 — You already have your Gemini API Key ✅
- It looks like: `AIzaSy...`
- Keep it safe, don't share it publicly

---

### Step 2 — Upload code to GitHub
1. Go to https://github.com → Sign up / Log in
2. Click **New Repository**
   - Name: `pbrvits-chatbot`
   - Set to **Public**
   - Click **Create Repository**
3. Click **Add file** → **Upload files**
4. Upload these files:
   - `server.js`
   - `package.json`
   - Inside a folder called `public/` → upload `index.html`
5. Click **Commit changes**

---

### Step 3 — Deploy on Render.com
1. Go to https://render.com → Sign up free (use Google login)
2. Click **New +** → **Web Service**
3. Click **Connect GitHub** → Select your `pbrvits-chatbot` repo
4. Fill in settings:
   - **Name:** pbrvits-chatbot
   - **Region:** Singapore (closest to India)
   - **Runtime:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `node server.js`
   - **Instance Type:** Free
5. Scroll down to **Environment Variables** → Click **Add Variable:**
   - Key:   `GEMINI_API_KEY`
   - Value: `AIzaSy...` (paste your Google API key here)
6. Click **Create Web Service**
7. Wait ~2 minutes → You get a live URL:
   `https://pbrvits-chatbot.onrender.com` ✅

---

### Step 4 — Test it
Open your Render URL in browser — the chatbot should work!

---

### Step 5 — Add to College Website
Paste this into any page of pbrvits.ac.in:

```html
<!-- PBRVITS AI Chatbot -->
<iframe
  src="https://pbrvits-chatbot.onrender.com"
  width="100%"
  height="600px"
  style="border:none; border-radius:16px;">
</iframe>
```

---

## 💰 Cost
| Service | Cost |
|---------|------|
| Render.com | FREE |
| Google Gemini API | FREE (1500 requests/day) |
| **Total** | **₹0/month** |

---

## ❓ Troubleshooting
- **Chatbot not responding?** Check Render logs → Make sure `GEMINI_API_KEY` is set correctly
- **Slow first response?** Render free tier sleeps after 15 mins — first message takes ~30 sec to wake up
- **Want faster responses?** Upgrade Render to Starter plan ($7/month)
