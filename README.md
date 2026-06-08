# 🌞 BR Solar Energy Website

A modern, responsive, and production-ready solar energy business website built using **Next.js 14**, **MongoDB**, and **Resend Email API**.

This project represents a complete business-ready website including contact form, pricing, services, WhatsApp integration, and deployment support.

---

## 🚀 Live Features

- ✅ Fully Responsive Design (Mobile + Desktop)
- ✅ Modern UI with Tailwind CSS
- ✅ WhatsApp Floating Chat Button
- ✅ Contact Form with Database Storage
- ✅ Email Notifications using Resend
- ✅ Pricing Section
- ✅ Services Page
- ✅ About Page with Founder Profiles
- ✅ SEO Ready Structure
- ✅ Production Deployment Ready (Render)

---

## 🛠 Tech Stack

- **Frontend:** Next.js 14 (App Router)
- **Styling:** Tailwind CSS
- **Database:** MongoDB Atlas
- **Email Service:** Resend
- **Deployment:** Render
- **Icons:** React Icons

---

## 📂 Project Structure

```
app/
 ├── about/
 ├── contact/
 ├── pricing/
 ├── services/
 ├── api/
 │    └── contact/
 │         └── route.ts
components/
 ├── layout/
 │    └── Navbar.tsx
 ├── Footer.tsx
 ├── WhatsAppButton.tsx
lib/
 └── mongodb.ts
models/
 └── Lead.ts
public/
 └── images/
```

---

## 📬 Contact Form Flow

1. User submits form
2. Data stored in MongoDB
3. Email notification sent via Resend API
4. Admin receives inquiry instantly

---

## 🔐 Environment Variables

Create a `.env.local` file and add:

```
MONGODB_URI=your_mongodb_connection_string
RESEND_API_KEY=your_resend_api_key
EMAIL_USER=your_receiving_email
```

⚠️ Never commit `.env` file to GitHub.

---

## 🧩 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/br-solar-energy.git
cd br-solar-energy
```

Install dependencies:

```bash
npm install
```

Run development server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
npm start
```

---

## 🌍 Deployment (Render)

1. Push project to GitHub
2. Create new Web Service on Render
3. Add environment variables
4. Build Command:
   ```
   npm install && npm run build
   ```
5. Start Command:
   ```
   npm start
   ```

---

## 👨‍💼 Founders

### Bhushan Jain
- B.Tech (Electrical Engineering)
- 5+ Years Experience in Electrical Field
- Currently working as Ship Captain
- Expertise in Solar Planning & Energy Systems

### Ritesh Jain
- MCA (Master of Computer Applications)
- 5+ Years Experience in Technology
- Expertise in Software Systems & Digital Solutions

---

## 📈 Future Improvements

- Online Payment Integration (Razorpay/Stripe)
- Admin Dashboard
- Blog Section
- Analytics Integration
- Performance Optimization
- Dark Mode

---

## 📞 Business Information

📍 Burhanpur, Madhya Pradesh, India  
📧 info@brsolarenergy.com  
📱 +91 97705 81531  
📱 +91 91755 37554  

---

## ⭐ Project Status

Production Ready 🚀  
Client Ready 💼  
Deployment Supported 🌍  

---

## 📄 License

This project is proprietary and developed for business use.

---

### 🌱 Powering a Greener Tomorrow with Solar Energy ✨
