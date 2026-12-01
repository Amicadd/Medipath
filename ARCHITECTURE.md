# Medipath - Simple How It Works Guide

This file explains the project in plain English.

If you are new to full-stack apps, the easiest way to think about Medipath is:

- the frontend is what the user sees
- the backend is the main server
- the database stores the app's saved data
- the Python service does symptom analysis
- Ollama powers the medical chatbot

## 1. What This App Is

Medipath is a medical help app with two sides:

1. Patient side
   - users can describe symptoms
   - users can get emergency hospital suggestions
   - users can log in and use a dashboard
   - users can chat with a medical assistant

2. Hospital side
   - hospitals can register and log in
   - hospitals can manage doctors
   - hospitals can manage facilities
   - hospitals can see emergency requests

## 2. The 4 Main Parts

### 1. Frontend

This is the part the user opens in the browser.

- Folder: `Frontend/`
- Main file: `Frontend/src/App.js`
- Usually runs at: `http://localhost:3000` or `http://localhost:3001`

This part shows:

- home page
- login and signup screens
- user dashboard
- hospital dashboard
- maps
- chatbot UI

### 2. Backend

This is the main app server.

- Folder: `Backend/`
- Main file: `Backend/Program.cs`
- Main API URL: `https://localhost:7189/api`

This part handles:

- login
- signup
- reading and writing hospital data
- reading and writing patient data
- emergency requests
- chatbot requests to Ollama

### 3. Database

This is where saved app data lives.

Right now it stores things like:

- hospitals
- doctors
- facilities
- patients
- emergency requests

Current database:

- SQL Server instance: `.\SOLARWINDS_ORION`
- Database name: `MedipathDevApp`

### 4. Python AI Service

This is a separate small server used only for symptom analysis.

- File: `Frontend/app.py`
- Frontend target: `http://127.0.0.1:8001`

This part does:

- text symptom analysis
- audio transcription with Whisper
- severity checking
- department suggestion

### 5. Ollama

This is the chatbot model server.

Current setup:

- Host: `http://172.16.71.183:11434`
- Model: `gemma3:4b`

Important:

- the browser does not call Ollama directly
- the frontend sends chat messages to the .NET backend
- the .NET backend then sends the request to Ollama

## 3. Very Simple Picture

```text
Browser
  -> React frontend
     -> .NET backend
        -> SQL Server database
        -> Ollama
     -> Python symptom service
     -> Public map services
```

## 4. What Talks To What

### Frontend to backend

The frontend uses `Frontend/src/api.js` for normal app API calls.

That file points to:

- `https://localhost:7189/api`

It is used for things like:

- patient login
- hospital login
- hospital search
- doctor management
- facility management
- emergency requests
- chatbot requests

### Frontend to Python service

The frontend uses `Frontend/src/aiApi.js` for symptom analysis requests.

That file points to:

- `http://127.0.0.1:8001`

It is used for:

- symptom text analysis
- symptom voice analysis

### Frontend to Ollama

The frontend does not talk to Ollama directly.

Instead:

1. frontend sends message to backend
2. backend sends message to Ollama
3. backend sends answer back to frontend

This is done through:

- frontend helper: `Frontend/src/medicalChatApi.js`
- backend controller: `Backend/Controllers/ChatController.cs`

## 5. Main Frontend Screens

The app does not use URL routes like a typical React Router app.

Instead, `Frontend/src/App.js` switches screens using state.

Main top-level screens:

- home page
- hospital login
- hospital signup
- patient login
- patient signup
- hospital dashboard
- user dashboard
- public emergency map

Main dashboard pages for users:

- dashboard home
- emergency
- nearby hospitals
- medical assistant chat
- profile

Main dashboard pages for hospitals:

- dashboard overview
- emergency requests
- doctors
- facilities
- bed capacity

## 6. What Happens On The Home Page

Main file:

- `Frontend/src/App.js`

This is the main public landing page.

The user can:

- type symptoms
- use voice input
- choose language
- use emergency body-part selection

### Text symptom flow

1. User types symptoms
2. Frontend sends the text to the Python service
3. Python returns:
   - is it critical or not
   - which department fits best
   - likely condition
4. Frontend shows a result popup
5. If critical:
   - user goes straight to emergency map
6. If not critical:
   - user is asked to log in as a patient

### Voice symptom flow

1. User records audio
2. Frontend sends the audio file to the Python service
3. Python uses Whisper to convert audio to text
4. Python analyzes the text
5. Frontend shows the result

## 7. What The Python Service Does

Files:

- `Frontend/app.py`
- `Frontend/Input_handling.py`

In simple terms, this service is the "symptom checker."

It does these steps:

1. takes text or audio
2. if audio, turns it into text
3. checks the language
4. translates to English if needed
5. looks for important medical words
6. decides whether the case looks critical
7. picks a department like:
   - Cardiology
   - Neurology
   - Emergency
   - Pulmonology
8. sends the result back

Important:

- this service is not the chatbot
- this service is only for symptom analysis

## 8. Patient Login And Signup Flow

Frontend files:

- `Frontend/src/pages/Auth/UserSignup.js`
- `Frontend/src/pages/Auth/UserLogin.js`

Backend file:

- `Backend/Controllers/PatientsController.cs`

### Patient signup

1. User fills signup form
2. Frontend sends data to:
   - `POST /api/Patients/register`
3. Backend saves the patient in the database
4. Password is hashed before saving

### Patient login

1. User enters email and password
2. Frontend sends data to:
   - `POST /api/Patients/login`
3. Backend checks email and password
4. Backend sends user info back
5. Frontend saves:
   - `userEmail`
   - `userPhone`
6. Frontend opens the user dashboard

Important:

- patient login does not currently use a JWT token
- it mostly relies on saved email in `localStorage`

## 9. Hospital Login And Signup Flow

Frontend files:

- `Frontend/src/pages/Auth/HospitalSignup.js`
- `Frontend/src/pages/Auth/HospitalLogin.js`

Backend file:

- `Backend/Controllers/AuthController.cs`

### Hospital signup

1. Hospital fills the form
2. Hospital location is captured with browser geolocation or manual latitude/longitude
3. Frontend sends data to:
   - `POST /api/Auth/register`
4. Backend saves the hospital
5. Password is hashed before saving

### Hospital login

1. Hospital enters email and password
2. Frontend sends data to:
   - `POST /api/Auth/login`
3. Backend verifies the credentials
4. Backend returns a JWT token
5. Frontend saves:
   - `hospitalToken`
   - `hospitalEmail`
6. Frontend opens the hospital dashboard

## 10. Why `hospitalToken` Matters

Hospital dashboard APIs are protected.

That means the backend only allows them if a valid token is sent.

The frontend automatically attaches that token in:

- `Frontend/src/api.js`

So when hospital pages call:

- `/api/Doctors`
- `/api/Facilities`

the backend knows which hospital is making the request.

## 11. User Dashboard Flow

Main file:

- `Frontend/src/pages/User/UserDashboard.js`

This is the logged-in patient area.

It has these main modules:

- dashboard
- emergency
- nearby hospitals
- chatbot
- profile

### Dashboard analyzer

The dashboard has another symptom text box.

Flow:

1. user types symptoms
2. frontend sends them to Python service
3. result comes back
4. frontend switches to emergency routing with the suggested department

### Profile module

Flow:

1. frontend reads `userEmail` from `localStorage`
2. frontend loads profile from:
   - `GET /api/Patients/by-email/{email}`
3. if user edits profile:
   - frontend sends update to `PUT /api/Patients/{id}`

### Chatbot module

This is the medical assistant chat.

Flow:

1. user types question
2. frontend sends message to:
   - `POST /api/Chat/medical-assistant`
3. backend sends that message to Ollama
4. Ollama replies
5. backend returns the final text to frontend
6. frontend shows the answer in chat

## 12. Emergency Map Flow

Main file:

- `Frontend/src/pages/User/EmergencyMap.js`

This page is used for emergency routing.

Flow:

1. app knows which department is needed
2. browser gets the user's location
3. frontend calls:
   - `GET /api/Hospitals/search?specialty=...`
4. backend searches the database for matching hospitals
5. frontend puts hospitals on a Leaflet map
6. frontend draws route lines
7. user can request admission

If user requests admission:

1. frontend sends:
   - `POST /api/Requests/create`
2. backend saves a pending request
3. frontend keeps checking:
   - `GET /api/Requests/check-status/{requestId}`
4. hospital can later accept or decline

## 13. How Hospital Search Works

Backend files:

- `Backend/Controllers/HospitalsController.cs`
- `Backend/Repositories/HospitalRepository.cs`

Simple explanation:

The app tries to match the medical department to a hospital.

It checks:

- does the hospital have a facility with that department name
- does the hospital have a doctor with that specialization

So if the symptom analysis says `Cardiology`, the backend looks for hospitals where:

- a facility contains `Cardiology`
- or a doctor specialization contains `Cardiology`

## 14. Nearby Hospitals Page

Main file:

- `Frontend/src/pages/User/NearbyHospitals.js`

This page works differently from the emergency map.

It does not use your database for finding hospitals.

Instead it uses public map services:

- Overpass API to find nearby hospitals
- OSRM to draw routes
- OpenStreetMap tiles for the map

So:

- emergency map = uses your backend hospital data
- nearby hospitals page = uses public map data

## 15. Hospital Dashboard Flow

Main file:

- `Frontend/src/pages/Hospital/HospitalDashboard.js`

This is the admin side for hospitals.

Main modules:

- dashboard
- emergency requests
- doctors
- facilities
- bed capacity

### Hospital profile

The dashboard loads the hospital using saved email:

- `GET /api/Hospitals/by-email/{email}`

### Doctors module

Calls:

- `GET /api/Doctors`
- `POST /api/Doctors`
- `PUT /api/Doctors/{id}`
- `DELETE /api/Doctors/{id}`

What it does:

- shows doctors for the logged-in hospital
- lets the hospital add, edit, and delete doctors

Extra behavior:

- when a doctor is added, backend may auto-create a matching facility if needed

### Facilities module

Calls:

- `GET /api/Facilities`
- `POST /api/Facilities`
- `PUT /api/Facilities/{id}`
- `DELETE /api/Facilities/{id}`

What it does:

- lets the hospital mark facilities available or unavailable

### Emergency requests module

Calls:

- `GET /api/Requests/hospital/{hospitalId}`
- `POST /api/Requests/update-status/{requestId}`

What it does:

- shows incoming emergency requests
- hospital can accept or decline them

Important current limitation:

- this screen currently uses a hardcoded `hospitalId = 2`
- so it is not fully linked to the logged-in hospital yet

## 16. The Backend In Simple Terms

Main startup file:

- `Backend/Program.cs`

What it sets up:

- database connection
- services
- authentication
- CORS
- controllers
- Swagger
- HTTP client for Ollama calls

Main backend controllers:

- `AuthController.cs`
  - hospital login and signup

- `PatientsController.cs`
  - patient login, signup, profile

- `HospitalsController.cs`
  - hospital search and hospital profile lookup

- `DoctorsController.cs`
  - hospital doctor management

- `FacilitiesController.cs`
  - hospital facility management

- `RequestsController.cs`
  - emergency request create, check, accept, decline

- `ChatController.cs`
  - medical assistant chat through Ollama

## 17. The Chatbot Flow In Very Plain English

If the user sends a chat message:

1. React sends the message to the backend
2. the backend adds a system instruction so the model behaves like a medical assistant
3. the backend sends that request to Ollama
4. Ollama uses `gemma3:4b`
5. Ollama sends text back
6. backend sends the clean answer back to React
7. React shows it in the chat window

Why do it this way?

- easier to control in one place
- browser does not need direct access to Ollama
- easier to swap model later

## 18. Important Files To Know First

If you are new and want the shortest path to understanding the code, start here:

### Frontend

- `Frontend/src/App.js`
  - public app shell and screen switching

- `Frontend/src/api.js`
  - main backend API connection

- `Frontend/src/aiApi.js`
  - Python symptom service connection

- `Frontend/src/medicalChatApi.js`
  - chatbot connection to backend

- `Frontend/src/pages/User/UserDashboard.js`
  - patient dashboard

- `Frontend/src/pages/Hospital/HospitalDashboard.js`
  - hospital dashboard

- `Frontend/src/pages/User/EmergencyMap.js`
  - emergency map flow

- `Frontend/app.py`
  - Python symptom server

### Backend

- `Backend/Program.cs`
  - app startup

- `Backend/Controllers/PatientsController.cs`
  - patient APIs

- `Backend/Controllers/AuthController.cs`
  - hospital auth APIs

- `Backend/Controllers/HospitalsController.cs`
  - hospital search

- `Backend/Controllers/RequestsController.cs`
  - emergency request logic

- `Backend/Controllers/ChatController.cs`
  - Ollama chat proxy

## 19. Biggest Things To Remember

If you forget everything else, remember these:

1. React is the UI
2. .NET backend is the main server
3. SQL Server stores app data
4. Python service handles symptom analysis
5. Ollama handles chatbot answers
6. Emergency map uses your backend hospital data
7. Nearby hospitals page uses public map data
8. Hospital dashboard uses JWT token
9. Patient dashboard mostly uses saved email

## 20. Current Rough Edges

These are things that are important to know while working on the project:

1. The app uses state-based screen switching instead of normal URL routing
2. The symptom analyzer and chatbot are two different systems
3. Hospital emergency polling still has a hardcoded hospital id
4. Nearby hospitals page is separate from your own hospital database

## 21. One-Sentence Mental Model

Medipath is a React app that sends symptom analysis to Python, app data requests to .NET, stores records in SQL Server, and sends chatbot questions to Ollama through the backend.
