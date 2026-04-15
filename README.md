# SecureGate: Next-Gen Location-Based Society Security Platform

SecureGate is a comprehensive, real-time, AI-enhanced apartment visitor management platform designed for gated communities in India. It bridges the communication gap between security guards, residents, and society admins while leveraging machine learning heuristics and real-time sockets to ensure unparalleled safety.

---

## 🌟 Key Features

### 🏢 **Role-Based Workflows (Admin, Resident, Guard)**
SecureGate delivers three distinct, purpose-built dashboards designed for specific actors in a society setup:

#### 1. 🛡️ Guard Dashboard
* **Dynamic Visitor Creation:** Quickly log expected guests, recurring service staff (maids, milkmen), or unannounced visitors.
* **Integrated Face Capture:** Direct webcam integration via HTML5 Canvas using an optimal compression algorithm to quickly snap and store visitor snapshots natively within profiles for verification.
* **QR Code Fast Lane:** Built-in scanner to quickly allow entry to guests holding resident-generated Pre-Approved passes.
* **Live Anomaly Alerts:** Employs an intelligent algorithmic engine computing real-time anomalies for security flags:
  * **Late Night Alerts:** Flag movement past certain hours.
  * **Face Mismatch:** Tracks returning visitors pretending to be someone else.
  * **Rejection Spikes:** Flags phone numbers forcefully trying to enter repeated flats.
  * **Multi-Flat Mapping:** Detects visitors roaming unexpectedly across multiple flats on a single entry ticket.

#### 2. 🏠 Resident Dashboard
* **Instant Arrival Approval:** Instantly "Approve" or "Reject" guests showing up at the gate directly from the timeline view.
* **Pre-Approved QR Passes:** Generate digital QR code invites for friends, parties, or event guests. The code can be shared on WhatsApp directly, letting guests breeze past security.
* **Expected Visitors List:** Pre-warn the guard block regarding a delivery/maintenance worker arriving today.
* **Blocklists:** Revoke or permanently ban suspicious service staff from entering the flat territory.
* **🗣️ AI Real-time Localized Chat (Powered by Groq):** Provides native localized chatting. Features seamless conversational AI translation between English, natively-scripted Hindi (Devanagari), and Marathi. Uses LLaMA 3.3 Versatile models for lightning-fast localized guard-resident coordination seamlessly bridging the gap of vernacular language barriers.
* **Speech-to-Text Fallbacks:** Leverage Web Speech APIs to communicate quickly.

#### 3. 👑 Society Admin Dashboard
* **Bird's Eye Analytics:** Complete transparency of all gate entries, inside populations, and exited visitors.
* **Staff/Resident Role Control:** Securely assign or revoke dashboard permissions determining who manages what.
* **Actionable Exports:** Direct clean HTML-to-PDF export functionalities extracting filtered tracking logs to official Society PDF records instantly.
* **Privacy Controls:** Strict visibility barriers—only shows necessary verified data without unnecessary mock data fields.

### ⚡ **Core System Capabilities**
* **Instant Real-Time Sync:** Data moves at the speed of light globally using Firebase Firestore `onSnapshot` combined with active Socket.IO fallback channels. Dashboards update actively without page reloading.
* **Registration Fallbacks:** Heavily optimized profile synchronization using cached `localStorage` fallback locks ensuring smooth role assigning without route race conditions.
* **Zero Map Dependencies:** Cleanly engineered text-based building allocations providing superior multi-platform responsiveness free of massive leaflet hydration crashes.

---

## 💻 Tech Stack

### Frontend Architecture
* **React 19 & Vite:** Next-gen extremely fast frontend mounting natively written with React 19.
* **Tailwind CSS v4 & Framer Motion:** Stunningly sleek, glassmorphic UI loaded with micro-animations conveying dynamic interactive aesthetics.
* **Recharts:** Highly customizable analytics graphing.
* **html-qrcode & react-qr-code:** Integrated robust QR capabilities.
* **Lucide React:** Scalable optimized iconography.

### Backend & Cloud Architecture 
* **Firebase (Auth & Firestore DB):** Heavily secure multi-tenant Authentication mechanism alongside highly-scalable NoSQL Document stores handling all the heavy telemetry lifting.
* **Node.js & Express.js server:** Highly versatile custom API.
* **Socket.IO:** Powers instant multi-client broadcasting features like emergency triggers and inter-Dashboard chat sockets.
* **Groq AI Engine:** Leverages raw inference speeds of `llama-3.3-70b-versatile` under the hood to calculate and transcribe real-time natural language localized dialogues.

---

## ⚙️ Environment Configuration

To run this platform smoothly on your local machine, setup your environment files:

#### Frontend (`client/.env`)
```env
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_bucket.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_id
VITE_FIREBASE_APP_ID=your_app_id
```

#### Backend (`server/.env`)
```env
PORT=3001
GROQ_API_KEY=your_groq_api_key
```

---

## 🚀 Running Locally

1. **Install Root Constraints:** Run `npm install` gracefully handling all Vite environments.
2. **Launch Server:** Navigate to `/server` and run `npm run dev` initiating the Node/Groq Translation socket servers.
3. **Launch Client:** Navigate to `/client` and run `npm run dev` launching the main unified frontend portal.
4. **Deploy Security Rules:** Do not forget to publish your Firebase Firestore rules in the cloud enabling phone-locking constraints.

---

### *Designed entirely with cutting-edge rich visual aesthetics, functional logic, and absolute safety.* 🚀
