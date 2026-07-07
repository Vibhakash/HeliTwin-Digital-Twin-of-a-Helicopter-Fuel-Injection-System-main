# Setup Guide: HeliTwin - Digital Twin

## 1. Prerequisites
- **Python 3.9+** installed.
- **Node.js (v16+)** and npm installed.
- **MongoDB** running locally on default port `27017` (`mongodb://localhost:27017`).
- **Git**

## 2. Environment Variables
Create a `.env` file in the `backend/` directory with the following contents (replace with your credentials):
```env
SENDGRID_API_KEY=your_sendgrid_key
SENDGRID_SENDER=your_verified_sender_email
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_PHONE_NUMBER=your_twilio_number
ALERT_RECEIVER_PHONE=receiver_phone_number
ALERT_RECEIVER_EMAIL=receiver_email_address
```

## 3. Backend Setup
Navigate to the root directory and set up the Python environment:
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/macOS
source venv/bin/activate

pip install -r requirements.txt
```

To start the backend server:
```bash
cd backend
uvicorn main:app --reload
```
The backend API will be available at `http://localhost:8000`. 
MQTT simulation and anomaly detection run automatically in the background.

## 4. Frontend Setup
Open a new terminal and navigate to the nested frontend directory:
```bash
cd frontend/frontend
npm install
```

Start the React development server:
```bash
npm run dev
```
The dashboard will be available at `http://localhost:5173`.
