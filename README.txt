ROLEX RESELLER STORE — Render Starter

CONTENTS
- app.py: Flask application
- templates/index.html: storefront interface
- requirements.txt: Python dependencies
- render.yaml: Render deployment configuration
- .env.example: example environment variables

RUN LOCALLY
1. Install Python 3.10 or newer.
2. Open a terminal in this folder.
3. Run: python -m pip install -r requirements.txt
4. Run: python app.py
5. Open http://127.0.0.1:5000

DEPLOY TO RENDER
1. Upload this project to a GitHub repository.
2. In Render, choose New -> Web Service and connect the repository.
3. Render can use the included render.yaml, or enter:
   Build Command: pip install -r requirements.txt
   Start Command: gunicorn app:app
4. Add a strong SECRET_KEY environment variable in Render.

IMPORTANT LIMITATIONS
This is a starter/demo storefront, not a production payment system.
- No real payment gateway is connected.
- UTR text is NOT proof of payment; this demo does not verify payments.
- Orders and products are stored in browser localStorage and are not shared
  across devices or users.
- The demo admin product manager has no secure authentication.
- No license keys are issued.
Before accepting real payments, implement server-side database storage,
secure admin authentication, gateway API/webhook verification, rate limits,
input validation, HTTPS, and proper order/key delivery.
Never put API secrets, bot tokens, or admin passwords in frontend HTML/JS.
