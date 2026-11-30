[English](README.md) | Italiano

# WebChat – Frontend

Frontend WebChat, un'app di messaggistica veloce e responsive con comunicazione in tempo reale e un'interfaccia pulita e intuitiva.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?logo=socketdotio&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?logo=axios&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?logo=css3&logoColor=white)

**Autori:** Eglantin Jani ([@eglantinjani](https://github.com/eglantinjani)), Salvatore Gesualdo ([@salvatoregesualdo](https://github.com/salvatoregesualdo)), Gledjan Meta ([@GledianMeta](https://github.com/GledianMeta))

**Periodo:** settembre 2023

## Contesto

Progetto sviluppato in team per il corso **Web Fundamentals**.

## Funzionalità

- Registrazione e login, anche con Google
- Chat in tempo reale con testo, emoji e immagini
- Contatti e richieste di amicizia
- Profilo con immagine modificabile
- Tema chiaro o scuro e colori personalizzabili
- Analisi del codice con SonarQube

## Installazione

Requisiti: Node.js e il [backend della WebChat](https://github.com/webchat-project/webchat.backend) avviato.

```bash
git clone https://github.com/webchat-project/webchat.frontend.git
cd webchat.frontend
npm install
```

## Uso

```bash
npm start
```

L'app parte su `http://localhost:3000`.

## Documentazione

- [Relazione dell'analisi di sicurezza](report.pdf)

## Versioni

| Branch | Contenuto |
|---|---|
| [`main`](../../tree/main) | Versione finale |
| [`exam`](../../tree/exam) | Versione presentata all'esame |
| [`security`](../../tree/security) | Revisione di sicurezza con analisi SonarQube |

## Struttura

```
webchat.frontend/
├── report.pdf          # analisi di sicurezza
├── public/             # pagina HTML e immagini
├── sonar-project.properties
└── src/
    ├── pages/          # login, registrazione, home
    ├── components/     # chat, contatti, profilo, tema
    ├── styles/         # CSS
    └── utils/          # rotte API e cookie
```

## Licenza

MIT
