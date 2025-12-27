<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/1FWCoKGiAwSHBu_Xq07Pk_wTe50F2M8Kz

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`
_________________________________________________________________________________________________________________________________________________________________________________________

# 🛡️ Social Shield Upgraded

<div align="center">
  
  **An AI-powered chatbot that detects and analyzes scam messages to protect users from online fraud**
  
  [![Live Demo](https://img.shields.io/badge/Live-Demo-success?style=for-the-badge)](https://social-shield-upgraded.vercel.app/)
  [![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
  [![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
  [![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
  
</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Usage](#-usage)
- [API Integration](#-api-integration)
- [Deployment](#-deployment)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Overview

Social Shield Upgraded is an intelligent chatbot application designed to help users identify potential scam messages across various platforms including social media, email, SMS, and instant messaging. Powered by Google's Gemini AI, it analyzes message content to detect fraudulent patterns, phishing attempts, and other malicious communications.

### Why Social Shield?

In today's digital age, online scams and phishing attacks are increasingly sophisticated. Social Shield provides an accessible, user-friendly tool to help individuals protect themselves from:

- Phishing emails and messages
- Investment scams
- Romance scams
- Tech support fraud
- Prize and lottery scams
- Identity theft attempts

---

## ✨ Features

### 🔍 Scam Detection
- Real-time message analysis using advanced AI
- Pattern recognition for common scam tactics
- Detailed risk assessment and explanations

### 💬 Interactive Chat Interface
- Clean, modern UI for easy interaction
- Conversational AI that understands context
- Instant feedback on message authenticity

### 🎯 Smart Analysis
- Multi-layered verification process
- Identification of red flags and warning signs
- Educational insights about scam types

### 🚀 Performance
- Fast response times
- Built with modern web technologies
- Optimized for both desktop and mobile

---

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI library for building interactive interfaces
- **TypeScript** - Type-safe development
- **Vite** - Fast build tool and development server

### AI & Backend
- **Google Gemini API** - Advanced language model for scam detection
- **Custom AI Services** - Specialized message analysis logic

### Deployment
- **Vercel** - Cloud platform for seamless deployment

---

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v16 or higher)
- **npm** or **yarn**
- A **Google Gemini API key**

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/mandalarabinda349-boop/SOCIAL-SHIELD-UPGRADED.git
   cd SOCIAL-SHIELD-UPGRADED
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set up environment variables**
   
   Create a `.env.local` file in the root directory:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```
   
   > 🔑 Get your Gemini API key from [Google AI Studio](https://makersuite.google.com/app/apikey)

4. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

5. **Open your browser**
   
   Navigate to `http://localhost:5173` to see the application running.

### Build for Production

```bash
npm run build
# or
yarn build
```

The production-ready files will be in the `dist` directory.

---

## 📁 Project Structure

```
SOCIAL-SHIELD-UPGRADED/
├── components/          # React components
│   ├── Chat.tsx        # Main chat interface component
│   ├── Message.tsx     # Individual message component
│   └── ...
├── services/           # API and business logic
│   ├── gemini.ts       # Gemini API integration
│   └── scamDetector.ts # Scam detection service
├── App.tsx             # Main application component
├── index.tsx           # Application entry point
├── types.ts            # TypeScript type definitions
├── vite.config.ts      # Vite configuration
├── tsconfig.json       # TypeScript configuration
├── package.json        # Project dependencies
└── README.md           # Project documentation
```

---

## 💡 Usage

### Basic Usage

1. **Open the application** in your browser
2. **Paste or type** a suspicious message into the chat interface
3. **Submit** the message for analysis
4. **Review the AI's assessment** including:
   - Risk level (Low, Medium, High)
   - Detailed explanation of findings
   - Specific red flags identified
   - Recommendations for action

### Example Queries

Try analyzing messages like:
- "Congratulations! You've won $1,000,000. Click here to claim your prize!"
- "Your Amazon account has been suspended. Verify your information immediately."
- "I need you to send gift cards for an urgent work matter."

### Tips for Best Results

- Provide complete message content including sender information
- Include context if available (where the message came from)
- Be specific about any suspicious elements you've noticed

---

## 🔌 API Integration

### Gemini API Setup

The application uses Google's Gemini API for natural language understanding and scam detection.

**Configuration:**
```typescript
// services/gemini.ts
import { GoogleGenerativeAI } from '@google/generative-ai';

const genAI = new GoogleGenerativeAI(import.meta.env.GEMINI_API_KEY);
const model = genAI.getGenerativeModel({ model: 'gemini-pro' });
```

**API Call Example:**
```typescript
const result = await model.generateContent(prompt);
const response = result.response.text();
```

---

## 🌐 Deployment

### Deploy to Vercel

This project is optimized for Vercel deployment:

1. **Connect your repository** to Vercel
2. **Set environment variables** in Vercel dashboard:
   - `GEMINI_API_KEY`
3. **Deploy** - Vercel will automatically build and deploy your app

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/mandalarabinda349-boop/SOCIAL-SHIELD-UPGRADED)

### Other Platforms

The application can be deployed to any static hosting service:
- Netlify
- GitHub Pages
- AWS S3 + CloudFront
- Google Firebase Hosting

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

### How to Contribute

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. **Commit your changes**
   ```bash
   git commit -m 'Add some AmazingFeature'
   ```
4. **Push to the branch**
   ```bash
   git push origin feature/AmazingFeature
   ```
5. **Open a Pull Request**

### Development Guidelines

- Write clean, maintainable TypeScript code
- Follow existing code style and conventions
- Add comments for complex logic
- Test your changes thoroughly
- Update documentation as needed

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙏 Acknowledgments

- **Google AI Studio** for providing the Gemini API
- **Vercel** for hosting platform
- The open-source community for various tools and libraries

---

## 📞 Contact & Support

- **Live Demo**: [social-shield-upgraded.vercel.app](https://social-shield-upgraded.vercel.app/)
- **GitHub**: [@mandalarabinda349-boop](https://github.com/mandalarabinda349-boop)
- **Issues**: [Report a bug](https://github.com/mandalarabinda349-boop/SOCIAL-SHIELD-UPGRADED/issues)

---

## 🔮 Future Enhancements

- [ ] Multi-language support
- [ ] Historical analysis and learning
- [ ] Browser extension version
- [ ] Mobile app (iOS/Android)
- [ ] Community-driven scam database
- [ ] Email integration for automatic scanning
- [ ] Detailed reporting and statistics

---

<div align="center">
  
  **Stay Safe Online with Social Shield! 🛡️**
  
  If you find this project helpful, please consider giving it a ⭐️
  
</div>
