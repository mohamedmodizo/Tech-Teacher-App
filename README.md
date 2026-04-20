# Public Link Deployment

This package is ready to deploy so anyone can open it with a public URL.

## Best option: Render
1. Create a new GitHub repo.
2. Upload these files.
3. Go to Render and create a **Web Service** from that repo.
4. Render settings:
   - **Runtime:** Python 3
   - **Build Command:** leave blank
   - **Start Command:** `python app.py`
5. Deploy.
6. Render will give you a public link like:
   `https://your-app-name.onrender.com`

## Why this version works publicly
- It listens on `0.0.0.0` instead of `127.0.0.1`
- It uses the platform `PORT` environment variable
- It includes a `/health` endpoint for hosting checks

## Local test
```bash
python app.py
```

Then open:
```bash
http://127.0.0.1:8000
```

## Notes
- Your app fetches web pages live when users generate a lesson.
- On free hosting, the first request may be slow if the service has gone to sleep.
