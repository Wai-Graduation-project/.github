# 🩺 Wai - Arabic-First Health Platform

> **Wai** (وعي - "Awareness" in Arabic) is transforming healthcare accessibility for Arabic-speaking communities through AI-powered symptom screening, telehealth, and community support.

## 🌟 About Wai

Wai is a comprehensive health platform designed specifically for Arabic-speaking users, providing:

- **🤖 AI Triage System**: Explainable AI for intelligent symptom screening
- **👨‍⚕️ Telehealth Services**: Connect with verified medical specialists
- **👥 Community Support**: Condition-specific support groups and peer connections
- **🎓 Health Education**: Video series and interactive micro-assessments
- **🔐 Secure & Private**: HIPAA-compliant data handling and encryption

## 🛠️ Our Technology Stack

### Backend
- **Node.js** + **Express.js** - High-performance API and server
- **PostgreSQL** + **Drizzle ORM** - Robust data management
- **JWT & bcrypt** - Secure authentication
- **Nodemailer** - Email verification and notifications
- **Zod** - Runtime schema validation

### Features
- ✅ Complete authentication system with email OTP verification
- ✅ User and doctor registration with admin approval workflow
- ✅ JWT-based authentication with secure password hashing
- ✅ RESTful API + Admin dashboard (EJS + Bootstrap 5)
- ✅ Comprehensive validation and error handling
- ✅ Professional email templates for user communication

## 📦 Repositories

| Repository | Description | Status |
|------------|-------------|--------|
| [**wai-backend**](https://github.com/Wai-Graduation-project/wai-backend) | Node.js/Express API + Admin Dashboard | ✅ Active Development |
| **wai-mobile** | React Native mobile application | 🔄 Coming Soon |
| **wai-ai-triage** | AI symptom screening engine | 🔄 Coming Soon |
| **wai-docs** | Documentation and guides | 🔄 Coming Soon |

## 🚀 Quick Start

### Backend Setup

```bash
# Clone the repository
git clone https://github.com/Wai-Graduation-project/wai-backend.git
cd wai-backend

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Edit .env with your configuration

# Run database migrations
npm run db:migrate

# Start development server
npm run dev
```

Server runs at `http://localhost:3000`

## 📖 Documentation

- **[Authentication Guide](https://github.com/Wai-Graduation-project/wai-backend/blob/main/AUTH_GUIDE.md)** - Complete auth system documentation
- **[API Documentation](https://github.com/Wai-Graduation-project/wai-backend/blob/main/README.md#api-documentation)** - API endpoints and usage
- **[Database Guide](https://github.com/Wai-Graduation-project/wai-backend/blob/main/DRIZZLE_GUIDE.md)** - Drizzle ORM and schema management
- **[Validation Guide](https://github.com/Wai-Graduation-project/wai-backend/blob/main/VALIDATION_GUIDE.md)** - Zod validation schemas

## 🤝 Contributing

We welcome contributions from the community! Here's how you can help:

1. **Report Bugs**: [Open an issue](https://github.com/Wai-Graduation-project/wai-backend/issues/new) describing the bug
2. **Suggest Features**: Share your ideas for improvements
3. **Submit Pull Requests**: Fork, create a feature branch, and submit a PR
4. **Improve Documentation**: Help us make our docs clearer and more comprehensive

### Development Guidelines

- Follow JavaScript ES Modules best practices
- Use conventional commits (feat:, fix:, docs:, etc.)
- Write clean, commented, and maintainable code
- Ensure all tests pass before submitting PR
- Maintain separation between API and MVC layers

## 🎯 Project Status

### ✅ Completed
- User and Doctor authentication system
- Email OTP verification
- JWT token-based authorization
- Password reset flow
- Database schema with Drizzle ORM
- Admin dashboard with Bootstrap 5
- Comprehensive validation with Zod
- Professional email templates

### 🔄 In Progress
- AI symptom triage integration
- Community support features
- Telehealth booking system
- Mobile application

### 📋 Planned
- Two-factor authentication (2FA)
- Social login (Google, Facebook)
- Health records management
- Appointment scheduling
- Video consultation integration
- Payment gateway integration
- Arabic language localization

## 👥 Team

Built by a dedicated team of developers and healthcare professionals committed to improving healthcare accessibility for Arabic-speaking communities.

## 📄 License

This project is licensed under the ISC License.

## 🔗 Connect With Us

- **Organization**: [Wai Graduation Project](https://github.com/Wai-Graduation-project)
- **Backend Repo**: [wai-backend](https://github.com/Wai-Graduation-project/wai-backend)
- **Issues**: [Report a Bug](https://github.com/Wai-Graduation-project/wai-backend/issues)

---

<div align="center">

**Made with ❤️ for the Arabic-speaking healthcare community**

*Empowering health awareness through technology*

</div>
