# EduGrant – Intelligent Scholarship Aggregation and Recommendation System

EduGrant is a web-based scholarship aggregation and recommendation platform designed to help students discover relevant scholarship opportunities across India. It brings scholarship information from multiple government portals, corporate foundations, NGOs, and other reliable sources into a centralized platform.

The system provides personalized scholarship recommendations based on students' academic performance, category, domicile state, gender, course, and socio-economic background, making scholarship discovery easier, faster, and more accessible.

## ✨ Key Features

- **Scholarship Aggregation:** Collects scholarship information from multiple reliable sources, including government portals, CSR initiatives, NGOs, and state scholarship portals using web scraping automation.
- **Personalized Recommendations:** Recommends scholarships based on students' profile information and eligibility criteria.
- **Smart Match Score:** Displays scholarship compatibility scores along with reasons explaining why a scholarship matches a student's profile.
- **Advanced Search & Filters:** Allows users to search, filter, and sort scholarships based on various parameters.
- **Student Profile Management:** Enables students to create and update profiles containing academic, personal, and socio-economic information.
- **Saved Scholarships:** Allows users to bookmark scholarships for quick access.
- **Deadline Notifications:** Sends email reminders for saved scholarships approaching their application deadlines (within 3 days).
- **User Authentication:** Secure sign-up and login functionality using Clerk.
- **Admin Dashboard:** Provides administrative functionality for managing scholarship data.
- **Dark & Light Mode:** Offers a customizable interface for a better user experience.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| Authentication | Clerk |
| Styling | CSS |
| Web Scraping | Python-based scraping automation |
| Email Notifications | Email service integration |
| Deployment | Vercel |

## 📚 Scholarship Data Sources

EduGrant aggregates scholarship opportunities from various reliable sources, including:

- National Scholarship Portal (NSP)
- HDFC Bank CSR
- MahaDBT
- Tata Trusts
- Reliance Foundation
- Azim Premji Foundation
- Bihar State Scholarship Portals
- Jharkhand State Scholarship Portals
- Other government and non-government scholarship platforms

*Note: Scholarship availability and information depend on the respective source websites.*

## ⚙️ System Workflow

1. Scholarship information is collected from multiple sources using web scraping automation.
2. Extracted scholarship data is processed and stored in MongoDB Atlas.
3. Students register and create their profiles on EduGrant.
4. The recommendation system evaluates scholarship eligibility using profile attributes and scholarship criteria.
5. Matching scholarships are displayed with compatibility scores and match explanations.
6. Students can save scholarships and receive email reminders before approaching deadlines.

## 🏗️ Project Architecture

**Frontend:** React.js provides the user interface and communicates with the backend through API requests.

**Backend:** Node.js and Express.js handle authentication-related integration, scholarship operations, recommendation logic, user management, and other application functionalities.

**Database:** MongoDB Atlas stores scholarship records, user information, saved scholarships, and related application data.

**Scraping Module:** Automated scraping scripts collect scholarship information from different online portals.

## 🚀 Getting Started

Follow these steps to run EduGrant locally.

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB Atlas account
- Clerk account

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/EduGrant.git
cd EduGrant
```

### 2. Install Dependencies

Install the frontend and backend dependencies according to the respective project directories.

```bash
cd frontend
npm install
```

```bash
cd ../backend
npm install
```

### 3. Configure Environment Variables

Create `.env` files in the relevant directories and configure the required environment variables.

Example:

```env
MONGODB_URI=your_mongodb_connection_string
CLERK_SECRET_KEY=your_clerk_secret_key
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
```

Add any additional environment variables required by your implementation, including email service credentials.

**Important:** Never commit actual API keys, database credentials, or secret environment variables to GitHub.

### 4. Run the Application

Start the backend server:

```bash
cd backend
npm run dev
```

Start the frontend:

```bash
cd frontend
npm run dev
```

Open the local URL displayed by Vite in your browser.

*Note: Update directory names and available npm scripts according to your repository structure.*

## 🎯 Project Objectives

- To centralize scholarship information from multiple sources into a single platform.
- To simplify scholarship discovery through personalized recommendations.
- To reduce the effort required to identify eligible scholarship opportunities.
- To help students track saved scholarships and important application deadlines.
- To improve accessibility to financial aid information for students across India.

## 🔮 Future Enhancements

- Integration with additional scholarship providers and portals.
- More advanced eligibility matching and recommendation algorithms.
- Improved scholarship data verification and update mechanisms.
- Multilingual support for improved accessibility.
- Enhanced analytics and scholarship insights.

## 👨‍💻 Project Information

**Project Name:** EduGrant

**Project Title:** Intelligent Web-Based Scholarship Aggregation and Recommendation System

**Domain:** Web Development | Educational Technology | Recommendation Systems

**Development Stack:** MERN

## 📄 License

This project was developed for academic purposes. All rights to third-party scholarship information and resources belong to their respective owners.

---

**EduGrant – Making Scholarship Discovery Simpler and Smarter.**
