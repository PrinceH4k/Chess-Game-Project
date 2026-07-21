<div align="center">
  <h1>♟️ Python CLI Chess Game</h1>
  <p>
    <a href="#-english">🇬🇧 English</a> | <a href="#-italiano">🇮🇹 Italiano</a>
  </p>

  <!-- Badges -->
  [![Continuous Integration (CI)](https://github.com/softeng2425-inf-uniba/project2-naur/actions/workflows/CI.yml/badge.svg)](https://github.com/softeng2425-inf-uniba/project2-naur/actions/workflows/CI.yml)
  [![Continuous Integration and Continuous Delivery (CI/CD)](https://github.com/softeng2425-inf-uniba/project2-naur/actions/workflows/CI-CD.yml/badge.svg)](https://github.com/softeng2425-inf-uniba/project2-naur/actions/workflows/CI-CD.yml)
  ![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
  ![Docker](https://img.shields.io/badge/Docker-Supported-2496ED.svg)
  
  <br/>
  <img src="scacchiera.png" alt="CLI Chess Board" width="400">
</div>

---

# 🇬🇧 English

## 📖 About the Project

This project was developed as part of the **Software Engineering** course at the University of Bari Aldo Moro. The goal was to build a reliable, maintainable, and well-documented application by strictly applying Object-Oriented Design (OOD) principles and Agile software development methodologies.

The game allows two players to play chess locally on the same device via a Command Line Interface (CLI). Players take turns, and their moves are interpreted and validated using standard **algebraic notation**.

## 🚀 Key Features

* **Full Ruleset Implementation:** Complete support for official chess rules, including special moves like *Castling (kingside and queenside)*, *En Passant*, and *Pawn Promotion*.
* **Game Outcome Detection:** Automatic detection of Check, Checkmate, Stalemate, and Draw by insufficient material. Manual options for resigning or offering a draw are also included.
* **Algebraic Notation:** Intuitive move input using standard notation (e.g., `e4`, `Nf3`, `0-0`, `Bxc4`).
* **CLI Interface:** Clean and readable rendering of the chessboard and pieces directly in the terminal.
* **Containerized Execution:** Run the game instantly anywhere using Docker, without worrying about local dependencies.

## 🛠️ Technologies & Skills Showcased

This repository serves as a portfolio piece demonstrating various Software Engineering practices:

* **Language:** Python
* **Architecture & Design:** Object-Oriented Programming (OOP), Design Patterns, Domain-Driven Design, UML (Class and Sequence Diagrams).
* **Methodology:** Agile Development (Scrum-based with Sprints), GitHub Flow.
* **DevOps & Automation:** Continuous Integration (CI) and Continuous Delivery (CI/CD) pipelines using GitHub Actions.
* **Deployment:** Docker and GitHub Container Registry (GHCR).
* **Testing:** Code coverage through Unit Testing and static analysis tools.

## 🎮 Quickstart

The fastest way to launch the game without installing local dependencies is via **Docker**. Make sure Docker is installed and running, then execute:

```bash
docker run --rm -it ghcr.io/softeng2425-inf-uniba/scacchi-naur:latest