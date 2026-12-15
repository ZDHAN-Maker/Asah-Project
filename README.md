

Collection of full-stack web development projects, backend REST APIs, and assessments built during the **Asah by Dicoding x Accenture** program.

## Overview

This repository houses multiple frontend, backend, and API testing modules completed throughout the Asah by Dicoding x Accenture curriculum, covering fundamental web development, interactive JavaScript apps, React applications, and Node.js/Hapi REST APIs.

## Tech Stack

Based on the modules in this repository:
- **Languages:** JavaScript (ES6+), HTML5, CSS3
- **Frontend:** React, Vite (`personal-notes-app-starter`), Vanilla JavaScript (`todoapps`, `bookshelf-app-starter-project`, `Dasar Pemrograman Web`)
- **Backend & API:** Node.js, Hapi (`@hapi/hapi`), `nanoid` (`Bookshelf-API`, `notes-app-back-end`)
- **Code Quality & Testing:** ESLint (`eslint-config-dicodingacademy`), Postman Collections (`BookshelfAPITestCollectionAndEnvironment`, `OpenMusic API V1/V2/V3 Test`)

## Project Structure

```text
Asah-Project/
├── Bookshelf-API/                          # Node.js + Hapi REST API for bookshelf management
├── BookshelfAPITestCollectionAndEnvironment/ # Postman test collection & environment for Bookshelf API
├── Dasar Pemrograman Web/                  # Fundamental HTML/CSS/JS web projects
├── OpenMusic API V1 Test/                  # Postman test files for OpenMusic API v1
├── OpenMusic API V2 Test/                  # Postman test files for OpenMusic API v2
├── OpenMusic API V3 Test/                  # Postman test files for OpenMusic API v3
├── bookshelf-app-starter-project/          # Frontend bookshelf web application
├── final-assessment/                       # Program final assessment files
├── notes-app-back-end/                     # Node.js backend service for notes app
├── personal-notes-app-starter/             # React + Vite personal notes web app
└── todoapps/                               # JavaScript to-do list web application
```

## Local Setup

Because each module is self-contained inside its own directory, navigate to the specific project folder you want to run:

1. Clone the repository:
   ```bash
   git clone https://github.com/ZDHAN-Maker/Asah-Project
   cd Asah-Project
   ```

2. Navigate into a module directory (for example, `Bookshelf-API` or `personal-notes-app-starter`):
   ```bash
   cd Bookshelf-API
   npm install
   npm run start
   ```
   Or for the React + Vite frontend module:
   ```bash
   cd personal-notes-app-starter
   npm install
   npm run dev
   ```
   For static HTML/CSS/JS modules (`Dasar Pemrograman Web`, `todoapps`, `bookshelf-app-starter-project`), open `index.html` in a browser or serve with a local static server.# Asah-Project
