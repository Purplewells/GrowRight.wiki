## 🧭 Overview - Hybrid USSD + Web App Crop Advisory System
# 🌱 Fertiliser & Input Calculator – Application Workflow

This system provides farmers with crop recommendations and local supplier contacts using a **hybrid architecture**:

- **USSD** for basic phone users with no internet access.
- **Mobile Web App (PWA)** for enhanced smartphone functionality.

## 🎯 System Goals

- Reach both smartphone and feature phone users.
- Deliver actionable agricultural insights.
- Enhance user experience via a progressive transition from USSD to mobile web.
- Enable feedback and advanced features for smartphone users.

## 🔁 Workflow: Hybrid Flow

### A. USSD Workflow

1. User dials `*123#`.
2. Navigates through menu:
   - Select Crop
   - Provide Location (LGA/GPS)
3. Receives a brief SMS summary:

Outcome 👍 
Use maize this season. Fertilise with NPK 20:10:10.
Supplier nearby: GreenAgro, 0802xxxxxxx
More info: agriapp.link/rec/1234

### B. Web App Workflow (PWA)

1. User opens the link from SMS (e.g., `agriapp.link/rec/1234`).
2. Views a detailed, mobile-friendly dashboard:
- 📋 Crop Recommendation Details
- 📍 Supplier Directory (GPS-based)
- 🌦️ Optional: Weather forecast for farm location
- 🧾 Downloadable guides (PDF/images)
- ✅ Feedback form (Was this useful?)

## 🧩 Functional Requirements

### Web App Features

- Home page with CTA: **“Start Recommendation”**
- Input form (crop type, region/GPS optional)
- Recommendation Viewer
- Supplier List with filter (LGA, GPS proximity)
- Feedback/Rating form
- Offline caching of last recommendation (PWA)

## 🛠️ Technical Stack

| Layer        | Tech Choice                  |
|--------------|------------------------------|
| Frontend     | React + Tailwind CSS         |
| PWA Support  | Workbox + Service Workers    |
| Backend API  | Node.js (Express)            |
| Database     | PostgreSQL or MongoDB        |
| Hosting      | Vercel / Netlify / Firebase  |

## 📱 Mobile Responsiveness & Offline Use

- Designed for 360px–768px screens (phones and small tablets)
- Fast load times, optimised for 2G/3G networks
- Minimal JS + compressed assets
- Offline support with service workers and localStorage
- Add-to-Home prompt with Web App Manifest

## 🔒 Security Considerations

- Rate limit USSD access by phone number
- Tokenised links for web app access (expire in 7 days)
- HTTPS APIs only
- Phone number anonymisation in analytics

## 🔢 Example Session

**USSD**
Welcome to AgroSupport
- Get Crop Advice
- Find Supplier
- Exit

1
Choose crop:
Maize
Rice

2
Enter LGA Code:
LG123

[SMS Sent to User]
Use maize this season. More info:
agriapp.link/rec/1234

**Web App**
- User sees:
  - Crop: Maize
  - Season: Rainy
  - Fertiliser: NPK 20:10:10
  - Supplier: GreenAgro
  - Map: [Supplier Map Pin]
  - Feedback: 👍 👎

## 🧱 Suggested Directory Structure (Web App)


## 🔜 Future Enhancements

- ✅ Machine learning–driven recommendations
- ☁️ Integration with weather APIs
- 🔊 Voice assistant or IVR fallback
- 📊 Farmer dashboard with yield tracking

MIT License – Built for rural agricultural access and innovation.


