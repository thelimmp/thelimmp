# Hola, soy Andersson C. 👋

**Ingeniería de Sistemas · IA / Machine Learning · Ciberseguridad · Desarrollo Full-Stack y Mobile**

---

### Sobre mí

Soy estudiante de **Ingeniería de Sistemas** en la **Universidad Nacional del Altiplano (UNA Puno, Perú)**, enfocado en construir software práctico, modular y con pruebas automatizadas en **IA/ML, ciberseguridad aplicada, backend/full-stack y apps Android *on-device***.

- **Investigación actual:** Modelos de Machine Learning para la detección de códigos QR potencialmente maliciosos (*quishing*) en espacios públicos — proyecto de tesis y artículo científico en desarrollo.
- **Lo que construyo:** Pipelines end-to-end de ML y PLN, visión por computadora en Android (LiteRT/TFLite), sistemas web seguros y contenedores Docker.
- **Disponibilidad:** Abierto a **prácticas, roles junior y proyectos colaborativos en modalidad remota**.

---

### Stack tecnológico

**Lenguajes**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**IA / ML y Ciencia de Datos**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![LiteRT / TFLite](https://img.shields.io/badge/LiteRT%20%2F%20TFLite-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)

**Web, Backend y Mobile**

![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)

**Seguridad, Bases de Datos e Infraestructura**

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

### Portafolio de Proyectos (16 repositorios públicos)

#### IA, Machine Learning y Ciencia de Datos

- [`phishing-url-analytics`](https://github.com/thelimmp/phishing-url-analytics) — Plataforma de análisis probabilístico de URLs phishing (Python, Streamlit, Scikit-learn 1.8, Plotly): escáner en vivo explicable, evaluación por lote CSV, laboratorio bayesiano `LR+/LR−`, modo oscuro/claro, CLI, Docker, 16 tests `pytest` y CI.
- [`chatbot-unap`](https://github.com/thelimmp/chatbot-unap) — Asistente semántico institucional (Python, Streamlit, BETO + Sentence-BERT, fallback ligero TF-IDF+MLP, Plotly) sobre 42 documentos verificados con control anti-alucinación, toggles oscuro/claro y CPU/GPU, CLI, pesos BETO en Release `v1.0.0`, Docker, 16 tests `pytest` y CI.
- [`qr-sentinel`](https://github.com/thelimmp/qr-sentinel) — Detector Android offline de phishing en códigos QR (*quishing*) en Kotlin (CameraX, ML Kit, BiLSTM 647 KB LiteRT, ROC-AUC 0.9993) con paridad Python–Kotlin 6/6, reglas heurísticas, 13 tests JUnit, CI y APK en Release `v1.0.0`.
- [`drowsiness-detector-android`](https://github.com/thelimmp/drowsiness-detector-android) — Detector Android de somnolencia en tiempo real (Kotlin, CameraX, ML Kit Face, CNN cuantizada INT8 de 37.6 KB LiteRT, 94.18 % acc) con histéresis de 3 s (`80 % / 50 %`), 9 tests JUnit, CI y APK en Release `v1.0.0`.

#### Ciberseguridad y Sistemas Empresariales

- [`cipherlab`](https://github.com/thelimmp/cipherlab) — Laboratorio de criptografía aplicada y MFA (Python/Flask, MongoDB 7, Docker): AES-256-GCM/CBC, DES, RSA-2048 OAEP, ECC P-256, simulación *tamper*, benchmark CSV con Matplotlib, JWT, TOTP MFA, OAuth2 CSRF, 12 tests `pytest` y CI.
- [`facturacion-electronica-sunat-php`](https://github.com/thelimmp/facturacion-electronica-sunat-php) — Facturación Electrónica SUNAT Perú (UBL 2.1) en PHP 8+ con firma XMLDSig RSA-SHA1 nativa, SOAP Beta + simulador local, A4/Ticket 80mm con QR oficial, Docker, 27 tests y CI.

#### Desarrollo Full-Stack y Web

- [`realtime-social-network`](https://github.com/thelimmp/realtime-social-network) — Red social en tiempo real PulseNet (React 18 + Vite, Express, Socket.IO, JWT, MongoDB 7, Docker Compose) con feed en vivo, likes/comentarios, chat general y privado persistido, amigos, 9 tests REST/WS y CI.
- [`docker-task-manager`](https://github.com/thelimmp/docker-task-manager) — Gestor de tareas contenedorizado de 3 capas (React 18 + Vite, Nginx reverse proxy, Express, MongoDB 7) con Docker Compose, prioridades/KPIs, modo oscuro/claro, 13 tests y CI.
- [`tienda-virtual-flask`](https://github.com/thelimmp/tienda-virtual-flask) — E-commerce TechStore en Flask y SQLite con roles Admin/Cliente (RBAC), stock real, carrito AJAX, cupón demo, modo claro/oscuro, `render.yaml`, `pytest` y CI.
- [`audio-spectrum-visualizer`](https://github.com/thelimmp/audio-spectrum-visualizer) — Visualizador de espectro FFT en tiempo real (Web Audio API + Canvas HiDPI: 4 modos, 4 paletas, MP3 local/micrófono/synth offline, 11 tests y CI) · [**Demo en vivo**](https://thelimmp.github.io/audio-spectrum-visualizer/).

#### Compiladores, Algoritmos, Simulación y Videojuegos

- [`electric-field-simulator`](https://github.com/thelimmp/electric-field-simulator) — Simulador 2D y 3D OpenGL de campo eléctrico y potencial (Python, PySide6, PyQtGraph, PyOpenGL, NumPy) con RK4 vectorizado, esfera de Fibonacci, relieve 3D, 16 tests `pytest` y CI.
- [`mini-compilador-cpp`](https://github.com/thelimmp/mini-compilador-cpp) — Compilador, optimizador AST, intérprete y transpilador C++17 de 5 fases para lenguaje estructurado en español, con pruebas unitarias y CI.
- [`php-to-cpp-transpiler`](https://github.com/thelimmp/php-to-cpp-transpiler) — Transpilador, optimizador AST e intérprete PHP → C++17 de 5 fases con inferencia de tipos, *scope hoisting*, 34 tests y CI.
- [`problema-transporte-heuristica`](https://github.com/thelimmp/problema-transporte-heuristica) — Solver y benchmark C++17 para el Problema de Transporte con heurística propia (`v1–v3`), Vogel/EN/Costo Mínimo, MODI exacto, 49 tests y CI.
- [`cpu-scheduling-simulator`](https://github.com/thelimmp/cpu-scheduling-simulator) — Simulador visual de planificación de CPU (Python, Tkinter + Matplotlib): 6 algoritmos, Gantt *Swimlane*, narrador en vivo, veredicto automático, CLI, 7 tests `pytest` y CI.
- [`castle-hero-2`](https://github.com/thelimmp/castle-hero-2) — Videojuego 2D de acción y plataformas en Godot Engine 3.4 (GDScript) con 3 héroes, 2 niveles, jefe final, controles táctiles y APK Android en Release `v1.0.0`.

> *Todos los 16 repositorios cuentan con documentación estandarizada en español, configuración reproducible y pruebas automatizadas/CI o artefactos en Releases.*

---

### Contacto

- **Autor:** **Andersson C.**
- **GitHub:** [@thelimmp](https://github.com/thelimmp)
<!-- TODO: Agregar enlaces de LinkedIn y Portafolio cuando estén listos -->
