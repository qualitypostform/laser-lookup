# Laser Lookup — Render Deployment

## Files
- `app.py` — Flask app
- `laser_lookup.html` — the price lookup tool
- `requirements.txt` — Python dependencies
- `render.yaml` — Render config

## Deploy Steps

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit — Laser Lookup"
   git remote add origin https://github.com/qualitypostform/laser-lookup.git
   git push -u origin main
   ```

2. **Create a new Web Service on Render**
   - Go to https://dashboard.render.com
   - Click **New → Web Service**
   - Connect your GitHub repo (`laser-lookup`)
   - Render will auto-detect `render.yaml` and fill in the settings
   - Click **Create Web Service**

3. **Done** — Render will build and deploy. Your app will be live at:
   `https://laser-lookup.onrender.com`

## Notes
- Free tier spins down after inactivity — first load may take ~30s
- To keep it always on, upgrade to a paid Render instance
