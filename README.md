# 🏢 Sabza Franchise!!!!!!!
Business development & lead generation platform designed to expand SABZA’s global presence in carbon credit markets.  

---

# 🎯 Overview  
**Sabza Franchise** is a business development and lead generation platform designed to expand SABZA’s global presence in carbon credit markets.  

It allows potential franchisees and partners to:  
- 🤝 Connect with SABZA  
- 📅 Book consultations  
- 🌍 Explore partnership opportunities  

The system captures leads through a **consultation form**, organizes them in a **MongoDB database**, and supports franchise expansion strategies across **target regions**.  

---

# 👥 User Preferences  
- Users want to **book a consultation** easily through a floating form.  
- Users expect **quick responses** and confirmation after submitting interest.  
- Users want clarity about SABZA’s **franchise benefits and how it works**.  
- Users expect a **professional and smooth UI/UX** for engagement.  

---

# 🏗️ System Architecture  

## 🧩 Architecture Overview  
The platform follows a **frontend–backend–database** model:  
- **Frontend**: React components providing UI/UX for consultation, global impact, and franchise details.  
- **Backend**: Flask API that handles consultation form submissions and saves them into MongoDB.  
- **Database**: MongoDB to store all consultation leads securely.  

---

## 🎨 Frontend Architecture  
- Built with **React and TailwindCSS** for styling.  
- Floating **Consultation Form** enables franchise booking requests.  
- Informational sections include:  
  - 🌍 **Global Impact Section** → highlights target regions and ideal partners.  
  - 🔗 **How It Works Section** → explains franchise process and benefits.  
- **Axios** is used for API calls.  
- State management with **React hooks**.  

---

## ⚙️ Backend Architecture  
- **Flask API** exposing endpoints for consultation and contact forms.  
- **Blueprints** organize routes (e.g., `contact_bp`).  
- **Flask-CORS** enabled for frontend integration.  
- MongoDB initialized with `init_db(app)`.  

---

## 🔄 Data Flow  
1. User opens the franchise page.  
2. Frontend displays **Consultation Form** and informational sections.  
3. User submits form → Axios sends POST request to Flask backend (`/api/contact/token_swapping`).  
4. Flask backend validates request and inserts data into MongoDB.  
5. Lead stored with metadata (lead type, org, source).  
6. Confirmation shown to user.  

---

# 🗄️ Data Storage Solutions  
- **MongoDB**: Stores leads (name, email, phone, date, time, message, source).  

---

# 🧱 Database Schema Design  
**Leads Collection**:  
- `name`  
- `email`  
- `phone`  
- `date`  
- `time`  
- `message`  
- `lead` (e.g., "Sabza Franchise")  
- `org` (e.g., "SABZA")  
- `source` (form source, e.g., "Consultation Form")  

---

# 🛠️ Development & Build Process  
- **Frontend**: React + Vite build process.  
- **Backend**: Flask app with modular blueprints.  
- **Database**: MongoDB initialized via `init_db(app)`.  
- Dev environment runs frontend on **port 5174–5177** and backend on **port 5050**.  

---

# 📦 External Dependencies  

## 🎨 Frontend  
- **React** (UI framework)  
- **Axios** (API requests)  
- **TailwindCSS** (styling)  
- **Lucide-react** (icons)  

## ⚙️ Backend  
- **Flask** (Python web framework)  
- **Flask-CORS** (cross-origin resource sharing)  
- **Flask-PyMongo** (MongoDB integration)  
- **dotenv** (environment variable management)  

## 🗄️ Database & Storage  
- **MongoDB Atlas** (lead storage).  

## 🛠️ Development Tools  
- **Vite** (frontend build tool)  
- **Node.js** (frontend runtime)  
- **Python** (backend runtime)  

---

## 🎨 Styling & Themes  
- **TailwindCSS** for styling consistency.  
- **Cards and Modals** for presenting information and forms.  
- **Clean minimal UI** optimized for lead capture.  

## How to run the project
- Make sure node and npm is installed
- Open bash terminal to root of project (Folder that holds both backend and frontend)
- Direct to folder containing backend (cd "backend")
- "py app.py" OR "python app.py" to run backend
- Open new terminal
- Direct to folder containing main project (cd "sabza-franchise-)
- "npm run dev" to run frontend

# 🚀 Deployment & Infrastructure

## 🎯 Overview
Sabza Franchise is deployed as containerized microservices on Kubernetes with secure HTTPS access enabled via cert-manager and Let's Encrypt.

## 🌐 Domain Setup
- Domain `franchise.sabza.me` points to the Kubernetes ingress IP.
- Verified using DNS tools (`nslookup`, `dig`).

## 🐳 Docker Containerization
- Frontend and backend services are containerized using Dockerfiles.
- Images are built and pushed to a container registry.

## ☸️ Kubernetes Manifests
- Manifests include:
  - Deployments for frontend and backend pods
  - Services exposing pods within the cluster
  - Ingress configured for `franchise.sabza.me` with TLS using cert-manager
  - Certificate resource in `sabza-namespace` linked to letsencrypt-prod ClusterIssuer

## 🔐 TLS & Security
- cert-manager manages automated issuance and renewal of TLS certificates via Let's Encrypt.
- Ingress is annotated for cert-manager to provision certs.

## 🔄 CI/CD & DevSecOps Pipeline
- Automated pipeline for:
  - Building Docker images
  - Scanning images for vulnerabilities (using Trivy/Snyk)
  - Pushing images to registry
  - Deploying updated manifests securely to the cluster

## ⚙️ Continuous Deployment with ArgoCD
- ArgoCD syncs manifests from Git repository.
- Automates deployment, rollback, and supports autoscaling configurations.

## ✅ Deployment Steps Summary
1. Set DNS for `franchise.sabza.me`
2. Build & push Docker images
3. Apply Kubernetes manifests (Deployment, Service, Ingress, Certificate)
4. Trigger CI/CD pipeline for secure deployment
5. Let ArgoCD manage deployment sync and autoscaling
6. Access app securely at `https://franchise.sabza.me`

---

# How to run locally  
- Build Docker images with `docker build`  
- Push images to your registry  
- Apply manifests with `kubectl apply -f <manifest>`  
- Use ArgoCD for GitOps-based deployment automation  
