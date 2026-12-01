<p align="center">
  <img src="assets/logoo.png" alt="Fit-Mi Logo" width="120" height="120" />
</p>

<h1 align="center">Fit-Mi — AI Smart Virtual Try-On & Wardrobe</h1>

<p align="center">
  <strong>Your AI-powered personal stylist and virtual dressing room. Try on endless styles, effortlessly.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android_%2F_iOS_%2F_Web-3DDC84?logo=flutter&logoColor=white" alt="Platform" />
  <img src="https://img.shields.io/badge/Language-Dart_%2F_Python-02569B?logo=dart&logoColor=white" alt="Language" />
  <img src="https://img.shields.io/badge/Frontend-Flutter-02569B?logo=flutter&logoColor=white" alt="UI" />
  <img src="https://img.shields.io/badge/Backend-Firebase_%2B_Flask-FFCA28?logo=firebase&logoColor=black" alt="Backend" />
  <img src="https://img.shields.io/badge/AI_Core-Latent_Diffusion_Models-blueviolet" alt="AI Core" />
  <img src="https://img.shields.io/badge/Version-1.0.0-orange" alt="Version" />
</p>

---

## 📖 About

**Fit-Mi** is an advanced, AI-powered Virtual Try-On and Smart Wardrobe application developed as a graduation project at **Helwan University** (Faculty of Computers and Artificial Intelligence, Computer Science Department). 

In today's digital age, online shopping lacks the ability to physically try on clothing, leading to high return rates and customer uncertainty. Fit-Mi bridges this gap by moving beyond traditional Generative Adversarial Networks (GANs) and utilizing **Latent Diffusion Models (LDMs)** combined with **Stable Diffusion** and textual inversion (`LaDI-VTON`). It generates high-resolution, photorealistic virtual try-on images that faithfully preserve garment textures and model poses. Furthermore, Fit-Mi acts as a trusted style advisor—recommending complementary items (accessories, footwear, outerwear) and offering a unique *"Generate Your Own Cloth"* feature.

---

## ✨ Features at a Glance

| Feature | Description |
| :--- | :--- |
| 🔐 **Authentication** | Secure sign-in and registration with Email/Password and **Google Sign-In** integration via **Firebase Auth**. |
| 🏠 **Home / Virtual Try-On** | Capture or upload photos of yourself and clothing items, select gender and category (**upper**, **lower**, **dresses**), and generate realistic try-on results. |
| 🤖 **AI-Powered Generation** | Uses dual-input conditioning (garment + model pose) alongside the **EMASC** (Enhanced Mask-Aware Skip Connection) module to retain high-frequency details. |
| 🛍️ **Smart Wardrobe** | Manage and organize your digital closet, save virtual try-on results, track favorite outfits, and view categorized clothing items effortlessly. |
| 💡 **Recommendation Systems** | Intelligent deep learning models (ResNet50 + Nearest Neighbors) that suggest matching garments based on texture/color and curate complementary accessories by gender. |
| ✨ **Generate Your Own Cloth** | Text-to-image stable diffusion prompt engineering combined with web scraping to create custom clothing designs and save them directly to your virtual wardrobe. |
| 👤 **Profile & Settings** | Manage user information, update passwords, and oversee account settings seamlessly. |

---

## 🖼️ Screenshots

### Authentication
<p align="center">
  <img src="docs/screenshots/Auth.png" alt="Sign Up & Sign In" width="100%" /><br />
  <sub><b>Sign Up to FitMi · Sign In with Email & Google</b></sub>
</p>

### Home & Virtual Try-On
<p align="center">
  <img src="docs/screenshots/Home.png" alt="Home Screen & Garment Selection" width="100%" /><br />
  <sub><b>Dashboard / Try-On Selection · Garment & Person Image Pairing</b></sub>
</p>

### Generated Image Card & Recommendations
<p align="center">
  <img src="docs/screenshots/Result.png" alt="Generated Image Card & Recommendations" width="100%" /><br />
  <sub><b>Virtual Try-On Result · Recommended Cloth · Complementary Items</b></sub>
</p>

### Navigation & Digital Wardrobe
<p align="center">
  <img src="docs/screenshots/Navigation_Wardrobe.png" alt="Navigation Drawer & Wardrobe" width="100%" /><br />
  <sub><b>Side Navigation Drawer · Wardrobe Categories (Upper, Lower, Dresses)</b></sub>
</p>

### Generate Your Own Cloth
<p align="center">
  <img src="docs/screenshots/Generate_Cloth.png" alt="Generate Your Own Cloth" width="100%" /><br />
  <sub><b>Text-to-Image Custom Design Generator & Wardrobe Export</b></sub>
</p>

---

## 🏗️ Architecture & AI Pipeline

### System Architecture
Fit-Mi follows a robust client-server architecture:
- **Mobile App (Frontend):** Built with **Flutter (Dart)** for cross-platform native performance.
- **Backend Services & Cloud:** Powered by **Firebase** (Firestore database, Firebase Storage for media handling, and Firebase Auth).
- **AI Model Server:** Built with **Flask (Python)**, hosting REST APIs (`/api/upload_and_generate_tryon`, `/get_cloth_rec`, `/get_comp_rec`) that connect the mobile app with deep learning models.
- **Research & Web Interface:** Implemented using **Streamlit** on Google Colab for interactive ML experimentation.

### Preprocessing Pipeline
Before feeding data into the diffusion model, images traverse a sequential 4-stage preprocessing pipeline:
1. **Background Removal:** `Rembg` with optional masks to isolate garments and models on clean white backgrounds.
2. **Human Parsing:** Self Correction for Human Parsing model trained on **ATR** (18 labels) and **LIP** (20 labels) datasets for semantic body part segmentation.
3. **Open Pose:** PyTorch OpenPose implementation for human pose estimation and 18-channel keypoint heatmaps.
4. **Dense Pose:** `detectron2` library integration for dense correspondence between image pixels and human body surface coordinates (UV maps).

---

## 📂 Project Structure

```text
Mobile-App/
├── android/                      # Android native configuration & Gradle
├── ios/                          # iOS native configuration & Podfile
├── assets/                       # App logo and static assets
├── lib/                          # Flutter Dart source code
│   ├── models/                   # Data models (User model, etc.)
│   ├── screens/                  # App screens & UI views
│   │   ├── authenticate/         # Sign in & Registration screens
│   │   ├── home/                 # Dashboard, GenerateImageCard, test views
│   │   ├── waredrobe/            # Wardrobe management screens
│   │   ├── ProfilePage.dart      # User profile management
│   │   ├── favourites_page.dart  # Saved favorites
│   │   ├── people_page.dart      # People/model views
│   │   ├── user_page.dart        # User account details
│   │   └── wrapper.dart          # Authentication state wrapper
│   ├── services/                 # API communication & Firebase services
│   ├── shared/                   # Reusable UI headers, constants, loading states
│   ├── widget/                   # Custom UI widgets (Navigation drawer, buttons)
│   ├── firebase_options.dart     # Firebase configuration
│   └── main.dart                 # Application entry point
├── web/                          # Web platform support
└── pubspec.yaml                  # Flutter dependencies & assets config
```

---

## ⚙️ Getting Started

### Prerequisites

- **Flutter SDK** (`>=3.2.6 <4.0.0`) installed.
- **Dart SDK**.
- Python 3.8+ (if running backend Flask APIs or AI models locally).
- Android Studio / Xcode for mobile emulation.
- A configured Firebase project with `google-services.json`.

### Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/Fit-Mi.git
   cd Fit-Mi/Mobile-App
   ```

2. **Install Flutter dependencies:**
   ```bash
   flutter pub get
   ```

3. **Configure Firebase:**
   - Place your `google-services.json` file inside `android/app/`.
   - Ensure `lib/firebase_options.dart` is correctly set up for your Firebase project.

4. **Run the application:**
   ```bash
   flutter run
   ```

---

## 📊 Evaluation & Results

Fit-Mi has been thoroughly evaluated against state-of-the-art virtual try-on benchmarks (**VITON-HD** for upper body and **Dress Code** for lower body & dresses):
- **Realism Metrics:** Outperforms competitors (CP-VTON, ACGPN, HR-VTON, PF-AFN) significantly in **FID** (Fréchet Inception Distance) and **KID** (Kernel Inception Distance) in unpaired settings.
- **Coherence Metrics:** Achieves superior or comparable **SSIM** (Structural Similarity) and **LPIPS** (Learned Perceptual Image Patch Similarity), proving exceptional preservation of clothing textures, patterns, and model identities.

---

## 👥 Authors & Acknowledgments

This project was proudly created as a Bachelor of Science graduation project by:
- **Batool Sherif Mohamed** (`202000195`)
- **Beshoy Ibrahim Asham** (`202000215`)
- **Tassneam Mohsen Samy** (`202000224`)
- **Thaowpsta Saiid Aziz** (`202000233`)
- **Ziad Mazhar Mahmoud** (`202000362`)
- **Ali Mohamed Mohamed** (`202000573`)

- **Supervised by:** Dr. Salwa Osama
- **Institution:** Helwan University — Faculty of Computers and Artificial Intelligence, Computer Science Department (June 2024).

---

## 📄 License
This project is developed for academic and educational purposes.
