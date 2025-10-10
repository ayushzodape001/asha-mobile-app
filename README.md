<div align="center">

# 🌿 ASHA Mobile App

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org/)

[![SIH 2025](https://img.shields.io/badge/SIH_2025-Problem_Statement_SIH25219-orange?style=for-the-badge)](https://sih.gov.in/)
[![Team](https://img.shields.io/badge/Team-Code_Crew-blueviolet?style=for-the-badge&logo=github)](https://github.com/ayushzodape001/asha-mobile-app)

### 💫 Empowering ASHA workers with technology for better healthcare delivery in rural India

</div>

---

## 👥 Team Code Crew

<div align="center">

| Role | Name | GitHub |
|------|------|--------|
| 👑 **Team Lead** | **Ayush Zodape** | [@ayushzodape001](https://github.com/ayushzodape001) |
| 💻 Developer | Divyanshu Patil | - |
| 💻 Developer | Rajashri More | - |
| 💻 Developer | Shruti Pagariya | - |
| 💻 Developer | Yash Wagh | - |
| 💻 Developer | Snehal Sonawane | - |

**Smart India Hackathon 2025 | Problem Statement: SIH25219**

</div>

## 📋 Overview

The ASHA Mobile App is a comprehensive digital solution designed to support Accredited Social Health Activists (ASHA) workers in their vital role of bridging the gap between rural communities and healthcare services. This app provides offline-first functionality, multilingual support, and seamless data synchronization to ensure continuous operation even in areas with limited connectivity.

## ✨ Features

### 🔄 Offline-First Architecture
- **SQLite Database**: Local data storage using Drift ORM
- **Auto-Sync**: Seamless synchronization with Firebase Firestore when online
- **Reliable Operation**: Works without internet connectivity

### 🌐 Multilingual Support
- **English & Hindi**: Complete localization support
- **Easy Language Switching**: One-tap language toggle
- **Cultural Relevance**: Tailored for Indian rural context

### 📊 Core Functionalities
- **Patient Management**: Digital records for villagers
- **Visit Scheduling**: Intelligent time table generation
- **Location Tracking**: GPS-based visit logging
- **Medicine Stock Management**: Real-time inventory tracking
- **Identity Verification**: Aadhaar/ID scanning with OCR
- **Photo & Document Upload**: Camera integration for reports

### 🤖 Smart Features
- **Auto Time Table Maker**: Priority-based scheduling algorithm
- **Disease Prediction**: AI-powered symptom analysis (future)
- **Voice Input**: Speech-to-text for data entry (future)

## 🛠️ Tech Stack

### Frontend
- **Framework**: Flutter
- **Language**: Dart
- **State Management**: Provider (planned)
- **Database**: Drift (SQLite wrapper)

### Backend & Services
- **Online Database**: Firebase Firestore
- **Authentication**: Firebase Auth
- **Storage**: Firebase Storage
- **Maps**: Google Maps API
- **OCR**: Google ML Kit

### Development Tools
- **Code Generation**: build_runner
- **Linting**: flutter_lints
- **Localization**: easy_localization

## 🚀 Installation

### Prerequisites
- Flutter SDK (3.9.2 or higher)
- Dart SDK
- Android Studio / VS Code
- Android/iOS device or emulator

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/asha-mobile-app.git
   cd asha-mobile-app
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Generate database code**
   ```bash
   flutter pub run build_runner build
   ```

4. **Run the app**
   ```bash
   flutter run
   ```

## 📱 Usage

### For ASHA Workers
1. **Login**: Authenticate using phone number or Aadhaar
2. **Daily Schedule**: View auto-generated visit plans
3. **Patient Visits**: Record interactions and health data
4. **Stock Management**: Update medicine inventory
5. **Offline Mode**: Continue working without internet

### Key Workflows
- **Patient Registration**: Scan ID or manual entry
- **Health Monitoring**: Track pregnancies, vaccinations
- **Emergency Response**: Quick access to critical contacts
- **Report Generation**: Automated health reports

## 📁 Project Structure

```
lib/
├── database/          # Drift database setup
├── models/           # Data models
├── screens/          # UI screens
├── services/         # Business logic & API calls
├── widgets/          # Reusable UI components
└── main.dart         # App entry point

assets/
└── lang/            # Translation files
    ├── en.json
    └── hi.json
```

## 🔧 Configuration

### Firebase Setup
1. Create a Firebase project
2. Enable Firestore, Auth, and Storage
3. Add `google-services.json` (Android) and `GoogleService-Info.plist` (iOS)
4. Configure security rules for data access

### Environment Variables
Create a `.env` file for API keys and configuration:
```
FIREBASE_API_KEY=your_api_key
GOOGLE_MAPS_API_KEY=your_maps_key
```

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow Flutter best practices
- Write tests for new features
- Update documentation
- Ensure offline functionality works

## 🏆 Smart India Hackathon 2025

<div align="center">

**Problem Statement ID: SIH25219**

This project is our submission for the Smart India Hackathon 2025, addressing the challenge of digitizing and empowering ASHA workers in rural India through innovative technology solutions.

### 🎯 Hackathon Goals
- ✅ Offline-first mobile application
- ✅ Multilingual support for rural users
- ✅ Smart scheduling and task management
- ✅ Real-time medicine inventory tracking
- ✅ OCR-based identity verification

</div>

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

<div align="center">

**Special Thanks To:**

🏛️ **Smart India Hackathon 2025** | Ministry of Education, Government of India  
🏥 **Ministry of Health & Family Welfare** | Government of India  
🌟 **National Health Mission** | Supporting ASHA Workers  
💙 **Flutter Community** | Amazing Open Source Tools  
❤️ **All ASHA Workers** | True Heroes of Rural Healthcare  

</div>

## 📞 Support & Contact

<div align="center">

For queries, support, or collaboration:

📧 **Email**: [ayushzodape001@gmail.com](mailto:ayushzodape001@gmail.com)  
🐛 **Issues**: [GitHub Issues](https://github.com/ayushzodape001/asha-mobile-app/issues)  
💬 **Discussions**: [GitHub Discussions](https://github.com/ayushzodape001/asha-mobile-app/discussions)  

</div>

---

<div align="center">

### 💝 Made with Love for India's Healthcare Heroes

**Team Code Crew** | Smart India Hackathon 2025  
*Innovating for a Healthier India* 🇮🇳

[![Star this repo](https://img.shields.io/github/stars/ayushzodape001/asha-mobile-app?style=social)](https://github.com/ayushzodape001/asha-mobile-app)
[![Follow @ayushzodape001](https://img.shields.io/github/followers/ayushzodape001?style=social)](https://github.com/ayushzodape001)

</div>
