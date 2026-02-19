📄 AI Fraud Claim Detector - Frontend
<div align="center"> <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/> <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind"/> <img src="https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=react-router&logoColor=white" alt="React Router"/> <img src="https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white" alt="Axios"/> </div><p align="center"> <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=1000&color=1B663E&center=true&vCenter=true&random=false&width=600&lines=AI-Powered+Fraud+Detection;Modern+React+Interface;Real-time+Analysis;Professional+UI%2FUX" alt="Typing SVG" /> </p>
📋 Table of Contents
<details> <summary>Click to expand</summary>
🌟 Overview

✨ Features

🎨 Color Theme

📁 Project Structure

🚀 Quick Start

📖 Pages & Components

🔗 API Integration

🎯 Core Functionality

📱 Responsive Design

🧪 Testing

🐛 Troubleshooting

📦 Dependencies

🤝 Contributing

📄 License

</details>
🌟 Overview
<div align="center"> <table> <tr> <td align="center"> <img src="https://img.icons8.com/color/96/000000/react-native.png" width="80px"/><br/> <b>React 18</b> </td> <td align="center"> <img src="https://img.icons8.com/color/96/000000/tailwindcss.png" width="80px"/><br/> <b>Tailwind CSS</b> </td> <td align="center"> <img src="https://img.icons8.com/color/96/000000/javascript.png" width="80px"/><br/> <b>JavaScript</b> </td> <td align="center"> <img src="https://img.icons8.com/color/96/000000/api.png" width="80px"/><br/> <b>REST API</b> </td> </tr> </table> </div>
The AI Fraud Claim Detector Frontend is a modern, professional React application that provides an intuitive interface for users to upload insurance claims and receive AI-powered fraud analysis. Built with React 18 and styled with Tailwind CSS, it offers a seamless user experience with real-time updates and comprehensive fraud reporting.

✨ Features
<div align="center"> <table> <tr> <td width="33%" align="center"> <img src="https://img.icons8.com/color/48/000000/security-checked.png"/><br/> <b>🔐 JWT Auth</b> <p>Secure login & registration</p> </td> <td width="33%" align="center"> <img src="https://img.icons8.com/color/48/000000/upload.png"/><br/> <b>📤 Smart Upload</b> <p>Drag & drop file upload</p> </td> <td width="33%" align="center"> <img src="https://img.icons8.com/color/48/000000/real-time.png"/><br/> <b>⚡ Real-time</b> <p>Live analysis updates</p> </td> </tr> <tr> <td width="33%" align="center"> <img src="https://img.icons8.com/color/48/000000/dashboard.png"/><br/> <b>📊 Dashboard</b> <p>Claim management</p> </td> <td width="33%" align="center"> <img src="https://img.icons8.com/color/48/000000/report.png"/><br/> <b>📈 AI Reports</b> <p>Detailed fraud analysis</p> </td> <td width="33%" align="center"> <img src="https://img.icons8.com/color/48/000000/responsive.png"/><br/> <b>📱 Responsive</b> <p>Works on all devices</p> </td> </tr> </table> </div>
🎨 Color Theme
<div align="center"> <table> <tr> <td bgcolor="#1b663e" width="80px" height="40px"></td> <td bgcolor="#185a37" width="80px" height="40px"></td> <td bgcolor="#154f30" width="80px" height="40px"></td> <td bgcolor="#124429" width="80px" height="40px"></td> <td bgcolor="#0f3923" width="80px" height="40px"></td> <td bgcolor="#0c2d1c" width="80px" height="40px"></td> <td bgcolor="#092215" width="80px" height="40px"></td> <td bgcolor="#06170e" width="80px" height="40px"></td> <td bgcolor="#030b07" width="80px" height="40px"></td> <td bgcolor="#000000" width="80px" height="40px"></td> </tr> <tr> <td><code>#1b663e</code></td> <td><code>#185a37</code></td> <td><code>#154f30</code></td> <td><code>#124429</code></td> <td><code>#0f3923</code></td> <td><code>#0c2d1c</code></td> <td><code>#092215</code></td> <td><code>#06170e</code></td> <td><code>#030b07</code></td> <td><code>#000000</code></td> </tr> </table> </div>
css
/* Tailwind Configuration */
colors: {
  primary: {
    50: '#e6f0ea',
    100: '#b3d1c0',
    200: '#80b397',
    300: '#4d946d',
    400: '#1a7544',
    500: '#1b663e', // Main primary
    600: '#185a37',
    700: '#154f30',
    800: '#124429',
    900: '#0f3923',
  }
}
📁 Project Structure

















<details> <summary><b>📂 Click to see full folder structure</b></summary>
text
ai-fraud-claim-frontend/
├── 📁 public/
│   ├── 📄 index.html
│   └── 📄 favicon.ico
├── 📁 src/
│   ├── 📁 components/
│   │   ├── 📁 layout/
│   │   │   └── 📄 Navbar.jsx
│   │   └── 📄 ProtectedRoute.jsx
│   ├── 📁 context/
│   │   └── 📄 AuthContext.js
│   ├── 📁 pages/
│   │   ├── 📄 Home.jsx
│   │   ├── 📄 Login.jsx
│   │   ├── 📄 Register.jsx
│   │   ├── 📄 Dashboard.jsx
│   │   ├── 📄 UploadContract.jsx
│   │   ├── 📄 Review.jsx
│   │   └── 📄 ReviewLoading.jsx
│   ├── 📁 services/
│   │   └── 📄 api.js
│   ├── 📄 App.js
│   ├── 📄 index.css
│   ├── 📄 index.js
│   └── 📄 setupTests.js
├── 📄 .gitignore
├── 📄 package.json
├── 📄 postcss.config.js
├── 📄 README.md
├── 📄 tailwind.config.js
└── 📄 tsconfig.json
</details>
🚀 Quick Start
<div align="center"> <table> <tr> <th>Step</th> <th>Command</th> <th>Description</th> </tr> <tr> <td>1️⃣</td> <td><code>git clone &lt;repository-url&gt;</code></td> <td>Clone the repository</td> </tr> <tr> <td>2️⃣</td> <td><code>cd ai-fraud-claim-frontend</code></td> <td>Navigate to frontend directory</td> </tr> <tr> <td>3️⃣</td> <td><code>npm install</code></td> <td>Install dependencies</td> </tr> <tr> <td>4️⃣</td> <td><code>npm start</code></td> <td>Start development server</td> </tr> </table> </div><div align="center"> <img src="https://img.shields.io/badge/URL-http%3A%2F%2Flocalhost%3A3000-1B663E?style=for-the-badge" alt="Local URL"/> </div>
📖 Pages & Components
🏠 Home Page
<details> <summary><b>Preview & Features</b></summary>
jsx
// Key Features
- Hero section with call-to-action
- Feature cards highlighting benefits
- Stats section with key metrics
- Responsive design
</details>
🔐 Authentication Pages
<div align="center"> <table> <tr> <th>Login Page</th> <th>Register Page</th> </tr> <tr> <td> - Email & password validation<br/> - Error handling<br/> - "Remember me" functionality<br/> - Link to registration </td> <td> - Full name, email, password fields<br/> - Phone number (optional)<br/> - Password strength validation<br/> - Auto-login after registration </td> </tr> </table> </div>
📊 Dashboard
jsx
// Features
├── 📋 Claims List
│   ├── Card view for each claim
│   ├── File name, size, date
│   └── Status indicator
├── ⬆️ Upload Button
│   └── Quick access to upload
└── 🔍 View Analysis Links
    └── Redirect to detailed review
⬆️ Upload Contract
<div align="center"> <table> <tr> <td align="center"><b>Drag & Drop Zone</b></td> <td align="center"><b>File Preview</b></td> <td align="center"><b>Upload Progress</b></td> </tr> <tr> <td>📁</td> <td>📄</td> <td>⏳</td> </tr> </table> </div>
jsx
// Supported File Types
✅ PDF (.pdf)
✅ Word Documents (.doc, .docx)
✅ Text Files (.txt)

// File Size Limit
📏 Maximum: 50MB
⏳ Review Loading
<div align="center"> <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=16&duration=2000&pause=500&color=1B663E&center=true&vCenter=true&width=435&lines=Scanning+claim+details...;Analyzing+document+structure...;Evaluating+risk+factors...;Generating+AI+report..." alt="Loading Messages"/> </div>
jsx
// Polling Mechanism
⏱️ First check: 2 seconds after upload
🔄 Subsequent checks: Every 3 seconds
⏰ Timeout: 2 minutes
📈 Review Page
jsx
// Report Sections
├── 📋 Executive Summary
├── 🚩 Detected Fraud Indicators
├── ⚠️ Critical Red Flags
├── 💡 Recommended Actions
└── 📊 Status & Metadata
🔗 API Integration
javascript
// api.js - Axios Configuration
const API_BASE_URL = 'http://localhost:8080';

// Interceptors
├── Request → Adds JWT token & X-User-Id
└── Response → Handles 401 unauthorized

// Endpoints
├── POST   /api/auth/login
├── POST   /api/auth/register
├── POST   /api/v1/claims/upload
├── GET    /api/v1/claims/user
└── GET    /api/fraud-analyses/claim/:claimId
🎯 Core Functionality
Authentication Flow
Upload & Analysis Flow








📱 Responsive Design
<div align="center"> <table> <tr> <th>Mobile (<640px)</th> <th>Tablet (640px-1024px)</th> <th>Desktop (>1024px)</th> </tr> <tr> <td>• Stacked layout<br/>• Full-width cards<br/>• Collapsed menu</td> <td>• 2-column grid<br/>• Adjusted padding<br/>• Visible navigation</td> <td>• 3-column grid<br/>• Side navigation<br/>• Max width container</td> </tr> </table> </div>
css
/* Tailwind Breakpoints */
sm: '640px',   // Mobile landscape
md: '768px',   // Tablets
lg: '1024px',  // Desktop
xl: '1280px',  // Large desktop
2xl: '1536px'  // Extra large
🧪 Testing
bash
# Run tests
npm test

# Run with coverage
npm test -- --coverage

# Watch mode
npm test -- --watch
<details> <summary><b>Test Coverage Goals</b></summary>
✅ Components: 80%

✅ Pages: 75%

✅ Context: 90%

✅ Services: 85%

</details>
🐛 Troubleshooting
<div align="center"> <table> <tr> <th>Issue</th> <th>Solution</th> </tr> <tr> <td><code>Claim ID undefined</code></td> <td>Clear localStorage and re-upload</td> </tr> <tr> <td><code>401 Unauthorized</code></td> <td>Login again (token expired)</td> </tr> <tr> <td><code>CORS Error</code></td> <td>Check gateway CORS configuration</td> </tr> <tr> <td><code>File too large</code></td> <td>Compress file (<50MB)</td> </tr> </table> </div>
📦 Dependencies
json
{
  "dependencies": {
    "@heroicons/react": "^2.2.0",
    "axios": "^1.13.5",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "react-router-dom": "^6.30.3",
    "react-scripts": "5.0.1",
    "tailwindcss": "^3.4.19"
  }
}
🤝 Contributing
<div align="center"> <table> <tr> <td align="center"> <b>1. Fork</b><br/> <img src="https://img.icons8.com/color/48/000000/code-fork.png"/> </td> <td align="center"> <b>2. Branch</b><br/> <img src="https://img.icons8.com/color/48/000000/git-branch.png"/> </td> <td align="center"> <b>3. Commit</b><br/> <img src="https://img.icons8.com/color/48/000000/save.png"/> </td> <td align="center"> <b>4. Push</b><br/> <img src="https://img.icons8.com/color/48/000000/upload.png"/> </td> <td align="center"> <b>5. PR</b><br/> <img src="https://img.icons8.com/color/48/000000/pull-request.png"/> </td> </tr> </table> </div>
Code Style Guidelines
javascript
// ✅ Do
import { useState } from 'react';
const Component = () => { ... }

// ❌ Don't
import React, { useState } from 'react';
class Component extends React.Component { ... }
📄 License
<div align="center"> <img src="https://img.shields.io/badge/License-MIT-1B663E?style=for-the-badge" alt="MIT License"/> <p>Copyright © 2024 AI Fraud Claim Detector</p> <p>Built with ❤️ for fraud detection</p> </div>
📬 Contact
<div align="center"> <a href="mailto:your.email@example.com"> <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/> </a> <a href="https://github.com/yourusername"> <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"/> </a> <a href="https://linkedin.com/in/yourprofile"> <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/> </a> </div>
<div align="center"> <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=4000&pause=1000&color=1B663E&center=true&vCenter=true&width=435&lines=Thanks+for+visiting!;Star+%E2%AD%90+if+you+like+it" alt="Footer"/> </div>
