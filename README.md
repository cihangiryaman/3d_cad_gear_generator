# CAD Gear Generator

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![FreeCAD](https://img.shields.io/badge/FreeCAD-E62E2E?style=for-the-badge&logo=freecad&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=three.js&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A web-based parametric gear design application that enables engineers and designers to create, customize, and export professional-grade gear models with real-time 3D visualization.

---

## Overview

Gear CAD Generator is a full-stack web application that combines the power of FreeCAD's parametric modeling engine with a modern web interface. Users can input precise gear parameters and instantly generate industry-standard STEP and STL files for manufacturing or 3D printing. The application features real-time 3D preview using Three.js, intelligent caching for faster generation, and multi-language support.

---

## Screenshots

![CAD-Page](<images/CAD-Page.png>)

![Register-Page](<images/Register-Page.png>)

---

## Features

### Core Features

| Feature | Description |
|---------|-------------|
| **Parametric Gear Generation** | Generate involute spur gears with customizable parameters including module, teeth count, pressure angle, helix angle, backlash, and profile shift |
| **Real-time 3D Preview** | Interactive 3D visualization powered by Three.js with orbit controls, zoom, and pan |
| **STEP File Export** | Export CAD-ready STEP files compatible with all major CAD software (SolidWorks, AutoCAD, Fusion 360, etc.) |
| **STL File Export** | Generate mesh files ready for 3D printing or simulation |
| **Involute Tooth Profile** | Mathematically accurate involute gear tooth geometry calculation |
| **Advanced Coefficients** | Fine-tune addendum, dedendum, and fillet coefficients for precise gear design |

### Platform Features

| Feature | Description |
|---------|-------------|
| **Smart Caching System** | LRU-based caching reduces regeneration time for frequently requested gear configurations |
| **User Authentication** | Secure JWT-based authentication with bcrypt password hashing |
| **Multi-language Support** | Built-in internationalization with Turkish and English language options |
| **Responsive Design** | Mobile-friendly interface with Bootstrap 5 |
| **Background Processing** | Async gear generation with thread pool executor for optimal performance |
| **Auto Cleanup** | Automatic cleanup of old generated files to manage storage |

---

## 🛠️ Tech Stack

### Backend
| Technology | Purpose |
|------------|---------|
| **Python 3.10+** | Core backend language |
| **FastAPI** | High-performance async web framework |
| **FreeCAD** | Parametric CAD engine for gear generation |
| **Pydantic** | Data validation and settings management |
| **MySQL** | User data and session storage |
| **python-jose** | JWT token generation and validation |
| **bcrypt** | Secure password hashing |

### Frontend
| Technology | Purpose |
|------------|---------|
| **HTML5/CSS3** | Page structure and styling |
| **JavaScript (ES6+)** | Client-side interactivity |
| **Three.js** | WebGL-based 3D rendering |
| **Bootstrap 5** | Responsive UI framework |
| **STLLoader** | 3D model loading for preview |

---

## 📁 Project Structure

```
GCG5/
├── backend/
│   ├── server.py           # FastAPI application & gear generation logic
│   ├── database.py         # MySQL database connection & operations
│   ├── userOperations.py   # User authentication & JWT handling
│   └── __init__.py
│
├── freecad/
│   ├── bin/                # FreeCAD binaries
│   ├── lib/                # FreeCAD libraries
│   ├── Material/           # Material definitions
│   └── Mod/                # FreeCAD modules
│
├── modules/
│   ├── pages/
│   │   └── gear_module.html    # Gear design interface
│   └── scripts/
│       └── GearModule.js       # 3D visualization & API interaction
│
├── pages/
│   ├── index.html          # Home page
│   ├── login.html          # User login
│   ├── register.html       # User registration
│   ├── about.html          # About page
│   ├── admin_panel.html    # Admin dashboard
│   └── navbar.html         # Navigation component
│
├── scripts/
│   ├── index.js            # Home page logic
│   ├── login.js            # Login functionality
│   ├── register.js         # Registration functionality
│   ├── navbar.js           # Navigation handling
│   └── translations.js     # i18n translation system
│
├── gear_cache/             # Cached gear files
├── generated_models/       # Output STEP/STL files
├── styles.css              # Global styles
├── LICENSE                 # MIT License
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- FreeCAD (portable version included)
- MySQL Server (XAMPP recommended)
- Node.js (optional, for development)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/GCG5.git
   cd GCG5
   ```

2. **Create virtual environment**
   ```bash
   python -m venv .venv
   .venv\Scripts\activate  # Windows
   source .venv/bin/activate  # Linux/Mac
   ```

3. **Install dependencies**
   ```bash
   pip install fastapi uvicorn mysql-connector-python pydantic python-jose bcrypt
   ```

4. **Setup MySQL database**
   - Start MySQL server
   - Create database named `Devdb`
   - Create `users` table with columns: `id`, `username`, `email`, `password_hash`

5. **Run the server**
   ```bash
   uvicorn backend.server:app --reload --host 0.0.0.0 --port 8000
   ```

6. **Access the application**
   - Open `pages/index.html` in your browser
   - Or serve with a local web server

---

## 📐 Gear Parameters

| Parameter | Description | Range |
|-----------|-------------|-------|
| Normal Module | Tooth size metric | > 0 |
| Number of Teeth | Total teeth count | ≥ 6 |
| Pressure Angle | Contact angle | 10° - 30° |
| Helix Angle | Helical gear angle | -45° - 45° |
| Backlash | Inter-tooth clearance | ≥ 0 |
| Profile Shift | Tooth profile offset | Any |
| Addendum Coefficient | Tip height factor | Default: 1.0 |
| Dedendum Coefficient | Root depth factor | Default: 1.25 |
| Fillet Coefficient | Root fillet size | Default: 0.38 |

---

## 📬 Contact

The project is a close-source but I can give you the source code if you ask me!

[![LinkedIn](https://custom-icon-badges.demolab.com/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin-white&logoColor=fff)](https://www.linkedin.com/in/cihangir-yaman/) 

---

<p align="center">
  <em>Built with ❤️ for mechanical engineers worldwide</em>
</p>
