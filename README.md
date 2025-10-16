# Proyecto Acacia Base

Este repositorio centraliza las tres aplicaciones del ecosistema **Acacia**:  
1. **Frontend** (React / Vite)  
2. **Backend** (Node.js / Express / Socket.io)  
3. **Sitio principal** (PHP / Nginx / MariaDB)

## Estructura

acacia-base/
├── docker-compose.yml
├── README.md
└── apps/
    ├── AcaciaProyecto-main/ # Frontend
    ├── backend-juego-acacia-main/ # Backend
    └── proyecto-acacia-master/ # Sitio PHP


## Cómo ejecutar

### Opción 1: Levantar todo el stack
docker compose up --build

### Opción 2: Correr un proyecto individual
docker compose up --build frontend
docker compose up --build backend
docker compose up --build php

### Puertos expuestos
Servicio	Puerto local	Descripción
Frontend	3000	React (Vite build / Nginx)
Backend	3001	Node.js API / Socket.io
PHP Site	8080	PHP + Nginx (acacia.red)
MariaDB	3306 (interno)	Base de datos

Con esto, cada aplicación se puede desplegar o probar por separado,
manteniendo aislamiento entre servicios y evitando conflictos.