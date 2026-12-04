# TaskFlow – Personal Task Management System

TaskFlow è una piattaforma full-stack per la gestione personale di progetti e task.

Permette agli utenti di creare progetti, organizzare attività, monitorare lo stato dei task e gestire le proprie scadenze.

---

## Tech Stack

### Backend
- ASP.NET Core Web API (.NET 8)
- Entity Framework Core
- SQL Server
- ASP.NET Core Identity
- JWT Authentication
- Swagger

### Frontend
- Angular
- TypeScript
- Tailwind CSS

---

## Architecture

Backend sviluppato con Layered Architecture:

Controller → Service → Repository → DbContext → Database

---

## Features

### Authentication
- Register / Login
- JWT Authentication

### Projects
- Creazione progetti
- Modifica ed eliminazione
- Visualizzazione progetti personali

### Tasks
- CRUD completo
- Stato task (Todo, InProgress, Done)
- Priorità
- Scadenze
- Ricerca e filtri

### Dashboard
- Statistiche task
- Monitoraggio attività

---

## Docker

L'applicazione può essere avviata con Docker Compose, includendo frontend Angular, API .NET e SQL Server.

```bash
cp .env.example .env
docker compose up --build
```

Il comando `cp .env.example .env` crea il file `.env` locale con le variabili necessarie a Docker.  
Prima dell’avvio, sostituisci i valori di esempio con una password SQL Server e una chiave JWT sicure.

Una volta avviata:

- Frontend: `http://localhost:4200`
- API / Swagger: `http://localhost:5271/swagger`

---

## Preview
> *Una breve panoramica delle schermate principali dell'applicazione.*

### Home page
<img width="1095" height="647" alt="home" src="https://github.com/user-attachments/assets/0316b907-5ee4-48b8-b1fb-0d2cfa07ac0c" />

### Dashboard Page
<img width="1099" height="641" alt="dashboard" src="https://github.com/user-attachments/assets/7bd2457f-e8a3-411c-93aa-a593e1e76ebc" />

### Progetto Page
<img width="1094" height="653" alt="progetto-task" src="https://github.com/user-attachments/assets/3b9a3d18-506c-4d38-9e91-0573d37cb8c0" />

---

## Future Improvements

- Pagination
- Sorting
- Deploy Cloud
