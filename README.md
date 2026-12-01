<div align="center">
  <h1>🌐 PlayNode</h1>
  <p>
    Piattaforma a microservizi per la gestione di partite e tornei connessa a dispositivi IoT in tempo reale.
    <br />
    <br />
    <img src="https://img.shields.io/badge/Java-11+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
    <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" alt="Spring Boot">
    <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
    <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
    <img src="https://img.shields.io/badge/MQTT-Mosquitto-3C5280?style=for-the-badge&logo=eclipsemosquitto&logoColor=white" alt="MQTT">
  </p>
</div>

---

## 🧐 Di cosa si tratta?

**PlayNode** è un sistema distribuito progettato per gestire tornei e partite dal vivo, integrando un'architettura backend a microservizi con componenti hardware/edge IoT (Arduino e Raspberry Pi) per la rilevazione automatica degli eventi di gioco.

Le funzionalità principali includono:
- **Autenticazione & Sicurezza:** Gestione accessi e sessioni stateless tramite token **JWT**.
- **Gestione Tornei e Partite:** Creazione tornei, abbinamenti, avanzamento turni e tracciamento match.
- **Telemetria IoT in Tempo Reale:** Ricezione eventi dai dispositivi di campo tramite protocollo **MQTT** e aggiornamento live dello schermo di gioco (`frontend/ui-locale/`).
- **Statistiche & Classifiche:** Aggregazione dati storici e metriche dei giocatori.

---

## 🏗️ Architettura del Sistema

Il backend è suddiviso in **4 microservizi indipendenti** sviluppati in Java/Spring Boot, supportati da un database relazionale **PostgreSQL**, dal broker **Eclipse Mosquitto** e dal **Web Server** per il frontend containerizzati su Docker:

```mermaid
flowchart LR
    IoT[Dispositivi IoT / Simulatori<br/>Arduino & Raspberry Pi] -->|MQTT| Broker[(Mosquitto Broker)]
    Web[Frontend Web & UI Locale<br/>Docker Web Server] -->|REST API / JWT| Auth[Auth Service :8081]
    Web -->|REST API / JWT| Game[Game Service :8080]
    Web -->|REST API / JWT| Stats[Stats Service :8082]
    Web -->|REST API / JWT| Tourn[Tournament Service :8083]
    Broker <--> Game
    Auth & Game & Stats & Tourn --> DB[(PostgreSQL)]
```

| Servizio | Porta Default | Responsabilità |
| :--- | :---: | :--- |
| **Game Service** | `8080` | Gestione stato partite, punteggi, timer e ricezione eventi MQTT dai dispositivi IoT. |
| **Auth Service** | `8081` | Registrazione utenti, login e generazione/validazione token JWT. |
| **Stats Service** | `8082` | Calcolo e consultazione delle statistiche di gioco e classifiche. |
| **Tournament Service** | `8083` | Creazione, configurazione e avanzamento dei tornei. |

---

## 📂 Struttura del Progetto

```text
PlayNode/
├── 📁 docker/
│   └── 📄 docker-compose.yml     # Orchestrazione container PostgreSQL, Mosquitto e Web Server
├── 📁 auth-service/              # Microservizio autenticazione JWT (Spring Boot)
├── 📁 game-service/              # Microservizio logica di gioco & client MQTT (Spring Boot)
├── 📁 stats-service/             # Microservizio statistiche e storico (Spring Boot)
├── 📁 tournament-service/        # Microservizio gestione tornei (Spring Boot)
├── 📁 frontend/
│   └── 📁 ui-locale/             # Vista real-time per lo schermo di gioco (punteggio, timer, IoT)
├── 📁 iot/                       # Componenti edge (Raspberry Pi) e simulatori Arduino
└── 📄 .env.example               # Template delle variabili d'ambiente
```

---

## ⚙️ Installazione e Setup

### Prerequisiti
- **Java JDK 11+**
- **Docker** e **Docker Compose**
- **Maven** *(opzionale: ogni microservizio include il wrapper `./mvnw` / `mvnw.cmd`)*

### 1. Clona la repository
```bash
git clone [https://github.com/angie-albi/PlayNode.git](https://github.com/angie-albi/PlayNode.git)
cd PlayNode
```

### 2. Configura le variabili d'ambiente
Crea il file `.env` partendo dal template fornito e compila i parametri richiesti (credenziali DB, porta/credenziali MQTT, `JWT_SECRET` e `CORS_ALLOWED_ORIGINS`):
```bash
cp .env.example .env
```

### 3. Avvia l'infrastruttura Docker
Dalla root del progetto, avvia i container del database (`playnode_postgres`), del broker MQTT (`playnode-mosquitto`) e del web server frontend (`docker-web-server-1`):
```bash
docker-compose --env-file .env -f docker/docker-compose.yml up -d
```
*(Per resettare completamente i volumi e ripartire da zero: `docker-compose --env-file .env -f docker/docker-compose.yml down -v`)*

### 4. Avvia i microservizi backend
In quattro terminali distinti (oppure tramite il tuo IDE), avvia ciascun servizio Spring Boot:
```bash
cd auth-service && ./mvnw spring-boot:run
cd game-service && ./mvnw spring-boot:run
cd stats-service && ./mvnw spring-boot:run
cd tournament-service && ./mvnw spring-boot:run
```

### 5. Accedi al Frontend
Una volta avviati sia i container Docker sia i microservizi backend, apri il browser all'indirizzo `http://localhost` (sulla porta esposta dal container `docker-web-server-1` nel file `docker/docker-compose.yml`) ed effettua il login per accedere a tornei, statistiche e alla vista `frontend/ui-locale/`.

> **Nota:** Non aprire il frontend tramite estensioni locali come *Live Server* di VS Code: l'applicazione deve essere servita dal container `docker-web-server-1` affinché il routing e le chiamate `fetch` autenticate verso i microservizi funzionino correttamente.

---

## 🔐 Credenziali di Accesso (Dati di Test)

Il database viene pre-popolato con utenze di test per tutti i ruoli applicativi. La password predefinita è uguale per tutti gli account: **`PlayNode2026!`**

| Ruolo | Username | Email | Password |
| :--- | :--- | :--- | :--- |
| 👑 **Admin Piattaforma** | `francesco_admin` | `francesco.dappiano@gmail.com` | `PlayNode2026!` |
| 🎮 **Admin Gioco** | `riccardo_gameadmin` | `riccardo.accatino@gmail.com` | `PlayNode2026!` |
| 🏢 **Gestore** | `mario_gestore` | `mario.rossi@gmail.com` | `PlayNode2026!` |
| 🧑 **Giocatore** | `angie_player` | `angie.albitres@gmail.com` | `PlayNode2026!` |
| 🧑 **Giocatore** | `lisa_player` | `lisa.bianchi@gmail.com` | `PlayNode2026!` |

*(Nota: i due account **Giocatore** permettono di simulare facilmente sfide e tornei tra più partecipanti).*

---

## 👥 Team e Contributi

Progetto sviluppato in team nell'ambito del percorso universitario in Informatica (UPO):

- **Angie Albitres**
- **Riccardo Accatino**
- **Matteo Lingua**
- **Francesco Dappiano**
