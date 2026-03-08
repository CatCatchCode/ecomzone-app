# ecomZone - iOS E-commerce Project

ecomZone is a full-stack e-commerce application consisting of a modern iOS frontend and a robust Node.js backend. The project features an AI-powered shopping assistant, analytics, and comprehensive order management.

## 🏗 Project Architecture

The project is divided into two main components:
- **[backend](file:///Volumes/VideoAPFS/projects/ios-project-ecom/backend)**: A Node.js/Express server providing RESTful APIs.
- **[ecomZone](file:///Volumes/VideoAPFS/projects/ios-project-ecom/ecomZone)**: A SwiftUI-based iOS application using SwiftData for persistence.

---



## 🚀 Backend Features

The backend is built with **Node.js**, **Express**, and **MongoDB**. It follows the MVC architecture and includes:

- **🔐 Authentication**: JWT-based secure authentication with password hashing using `bcryptjs`.
- **🤖 AI Integration**: OpenAI GPT-3.5 integration for:
  - Personalized recipe suggestions based on ingredients.
  - Smart product recommendations based on user preferences.
- **📊 Analytics**: Tracking user behavior and order trends.
- **🛒 Order Management**: Full lifecycle for products, carts, and orders.
- **💳 Payment Integration**: Placeholder for payment gateway processing.
- **🔔 Notifications**: Email notifications using `nodemailer`.
- **🛡 Security**:
  - `helmet` for secure HTTP headers.
  - `express-rate-limit` to prevent brute force.
  - `mongo-sanitize` against NoSQL injection.
  - `hpp` for parameter pollution protection.

---

## 📱 iOS App Features

The iOS frontend is built with **SwiftUI** and focuses on:

- **🎨 Modern UI**: Clean, responsive interface using the latest SwiftUI components.
- **📦 Data Persistence**: Uses **SwiftData** for local storage and item management.
- **🧭 Navigation**: `NavigationSplitView` for a professional multi-column layout on iPad and streamlined navigation on iPhone.
- **🛠 Development Tools**: Includes comprehensive Unit and UI tests.

---

## 🛠 Tech Stack

### Backend
- **Framework**: Express.js
- **Database**: MongoDB (Mongoose ODM)
- **AI**: OpenAI API
- **Logging**: Winston
- **Validation**: express-mongo-sanitize, hpp
- **Communication**: Nodemailer (Email)

### iOS
- **Language**: Swift
- **Framework**: SwiftUI
- **Database**: SwiftData
- **Architecture**: MVVM-ready

---

## 🏁 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+)
- [MongoDB](https://www.mongodb.com/)
- [Xcode](https://developer.apple.com/xcode/) (for iOS development)

### Backend Setup
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file based on the following template:
   ```env
   PORT=5000
   MONGO_URI=your_mongodb_uri
   JWT_SECRET=your_jwt_secret
   JWT_EXPIRES_IN=7d
   OPENAI_API_KEY=your_openai_key
   EMAIL_HOST=your_email_host
   EMAIL_PORT=your_email_port
   EMAIL_USERNAME=your_email_user
   EMAIL_PASSWORD=your_email_pass
   ```
4. Run the development server:
   ```bash
   npm run dev
   ```

### iOS App Setup
1. Open `ecomZone/ecomZone.xcodeproj` in Xcode.
2. Select your target device/simulator.
3. Build and run the project (`Cmd + R`).

---

## 📂 Project Structure

```text
ios-project-ecom/
├── backend/                # Node.js Express Backend
│   ├── src/
│   │   ├── config/         # App configuration
│   │   ├── controllers/    # Route controllers
│   │   ├── models/         # Mongoose models
│   │   ├── routes/         # API endpoints
│   │   └── utils/          # Shared utilities
│   └── ...
└── ecomZone/               # iOS Application
    ├── ecomZone/           # SwiftUI Source
    ├── ecomZoneTests/      # Unit Tests
    └── ecomZoneUITests/    # UI Tests
```

---

## 📄 License

This project is licensed under the ISC License.
