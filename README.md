English | [Italiano](README.it.md)

# WebChat – Frontend

WebChat frontend: a fast, responsive messaging app with real-time communication and a clean, intuitive interface.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?logo=socketdotio&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?logo=axios&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?logo=css3&logoColor=white)

**Authors:** Eglantin Jani ([@eglantinjani](https://github.com/eglantinjani)), Salvatore Gesualdo ([@salvatoregesualdo](https://github.com/salvatoregesualdo)), Gledjan Meta ([@GledianMeta](https://github.com/GledianMeta))

**Period:** September 2023

## Context

Web app developed with my team for the **Web Fundamentals** course.

## Features

- Sign-up and login, also with Google
- Real-time chat with text, emoji and images
- Contacts and friend requests
- Profile with editable picture
- Light or dark theme and custom colors
- Code analysis with SonarQube

## Installation

Requirements: Node.js and the running [WebChat backend](https://github.com/webchat-project/webchat.backend).

```bash
git clone https://github.com/webchat-project/webchat.frontend.git
cd webchat.frontend
npm install
```

## Usage

```bash
npm start
```

The app runs on `http://localhost:3000`.

## Documentation

- [Security analysis report](report.pdf)

## Versions

| Branch | Content |
|---|---|
| [`main`](../../tree/main) | Final version |
| [`exam`](../../tree/exam) | Version presented at the exam |
| [`security`](../../tree/security) | Security review with SonarQube analysis |

## Structure

```
webchat.frontend/
├── report.pdf          # security analysis
├── public/             # HTML page and images
├── sonar-project.properties
└── src/
    ├── pages/          # login, sign-up, home
    ├── components/     # chat, contacts, profile, theme
    ├── styles/         # CSS
    └── utils/          # API routes and cookies
```

## License

MIT
