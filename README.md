# Reinforcement Extractor Web App (DWG → Excel)
This app extracts reinforcement data (% steel, area, wall names) from DXF drawings (converted from DWG).

### 🚀 Deployment on Render.com
1. Go to [https://render.com](https://render.com) and log in (free account).
2. Click **New Web Service** → **Build and Deploy from a GitHub repository**.
3. Create a new GitHub repo and upload these files:
   - `server.py`
   - `requirements.txt`
   - `Procfile`
4. Set:
   - Runtime: **Python 3.11+**
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `uvicorn server:app --host 0.0.0.0 --port 10000`
5. Deploy. After a few minutes, your app will be live at something like:
   `https://reinforcement-extractor.onrender.com`

### 🧪 Usage
- Open the link in your browser.
- Upload a **DXF file** (converted from DWG).
- The app will generate an **Excel file** containing:
  - Wall name
  - Drawing filename
  - Concrete & steel areas
  - % Reinforcement
  - Parsing method / notes

### 🧰 Requirements
- Convert DWG → DXF (use Autodesk or ODA File Converter)
- Consistent layer names (`WALL`, `SHEAR`, etc.)
- Rebar text near each wall (`4Ø12@200`, `As=113 mm2/m`, `0.45%`, etc.)

Enjoy using your AI-powered reinforcement extractor!
