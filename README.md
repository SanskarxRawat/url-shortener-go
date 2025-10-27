# URL Shortener Go

A high-performance, ready-to-launch URL shortening platform implemented in Go. The system is architected for simplicity of deployment while delivering advanced analytics capabilities. Built atop Docker, PostgreSQL, ClickHouse, MongoDB, and Redis, it delivers reliable, scalable URL management and trackin

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Endpoints](#endpoints)
- [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Installation](#installation)
- [Usage](#usage)


## Features

- **Shorten URLs**: Generate unique and short aliases for URLs.
- **Analytics**: View analytics and metrics via Metabase dashboards.
- **Scalable Architecture**: Designed to scale horizontally to handle increased load.
- **Docker Compose Setup**: Easy setup and deployment using Docker Compose.

## Architecture

![diagram](docs/img/architecture.png)

This project follows a monorepo structure containing two main services:

1. **url-shortener-go Service**:
    - Saves aliases to storage and cache (for the first 24 hours).
    - Retrieves the full URL based on the alias and redirects to it.

2. **Alias-Gen Service**:
    - Uses a counter-based approach to generate aliases for full URLs.
    - Employs PostgreSQL to maintain the counter value.

## Endpoints

- **Create Alias**:
    - `POST /url`
    - Example Request Body: `{"url": "https://github.com/"}`
    - Example Response: `{'status': 'OK', 'alias': 'alias'}`

- **Redirect to Full URL**:
    - `GET /{alias}`
    - Redirects to the corresponding full URL.

- **Delete Alias**:
    - `DELETE /{alias}`
    - Response: `HTTP 200 OK` on success, `HTTP 200 OK` with `error` message in response if the alias doesn't exist.
    - Removes the full URL and alias from the storages.

## Getting Started

### Prerequisites

- Docker and Docker Compose installed on your machine.
- Set up Cloud MongoDB and update its URI in the config file `services/main/config/production.yaml`.

### Installation

1. Clone the repository:
    ```bash
    git clone https://github.com/SanskarxRawat/url-shortener-go.git
    ```
2. Navigate to the project directory:
    ```bash
    cd url-shortener-go
    ```
3. Build and run the Docker Compose setup:
    ```bash
    docker-compose up --build -d
    ```
4. Set up Metabase on `localhost:3000` with the following credentials to create dashboards and monitor metrics:
    - Host: `clickhouse`
    - Port: `8123`
    - Username: `default`
    - Password: (leave empty)

### Usage

1. Access the URL shortener service at [http://localhost:8080](http://localhost:8080).
2. For analytics and metrics dashboards, access Metabase at [http://localhost:3000](http://localhost:3000).
    - The service tracks `clicks`, which include information like:
        - Redirect Timestamp
        - Alias
        - User IP address
        - User Agent
        - Referrer
        - Latency of Redirect
        - Error If Exists
