<div align="center">
  <h1>♟️ Python CLI Chess Game</h1>

  <p><strong>Un'implementazione completa degli Scacchi da terminale sviluppata in Python.</strong></p>

  <!-- Badges -->
  [![Continuous Integration (CI)](https://github.com/softeng2425-inf-uniba/project2-naur/actions/workflows/CI.yml/badge.svg)](https://github.com/softeng2425-inf-uniba/project2-naur/actions/workflows/CI.yml)
  [![Continuous Integration and Continuous Delivery (CI/CD)](https://github.com/softeng2425-inf-uniba/project2-naur/actions/workflows/CI-CD.yml/badge.svg)](https://github.com/softeng2425-inf-uniba/project2-naur/actions/workflows/CI-CD.yml)
  ![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
  ![Docker](https://img.shields.io/badge/Docker-Supported-2496ED.svg)

  <img src="scacchiera.png" alt="Terminale Scacchiera" width="400">
</div>

<br/>

## 📖 Informazioni sul Progetto

Questo progetto è stato sviluppato come parte del corso di **Ingegneria del Software** presso l'Università degli Studi Aldo Moro di Bari. L'obiettivo era realizzare un'applicazione affidabile, manutenibile e ben documentata applicando rigorosamente i principi dell'Object-Oriented Design (OOD) e metodologie di sviluppo Agile.

Il gioco permette a due giocatori di sfidarsi sulla stessa postazione (Command Line Interface) alternandosi nelle mosse, le quali vengono interpretate e validate tramite la **notazione algebrica** ufficiale degli scacchi.

## 🚀 Funzionalità Principali

* **Regolamento Completo:** Supporto totale alle regole ufficiali, inclusi movimenti speciali come *Arrocco (lungo e corto)*, *En Passant* e *Promozione del pedone*.
* **Controllo degli Esiti:** Rilevamento automatico di Scacco, Scacco Matto, Stallo, Patta per insufficienza di materiale e possibilità di abbandono o proposta di patta manuale.
* **Notazione Algebrica Italiana:** Input delle mosse naturale e standardizzato (es. `e4`, `Cf3`, `0-0`, `Axc4`).
* **Interfaccia CLI:** Rendering pulito e leggibile della scacchiera e dei pezzi direttamente nel terminale.
* **Esecuzione Containerizzata:** Possibilità di avviare il gioco immediatamente e ovunque grazie a Docker.

## 🛠️ Tecnologie e Competenze Applicate

Questo progetto funge da vetrina per diverse pratiche di Ingegneria del Software:

* **Linguaggio:** Python
* **Architettura & Design:** Object-Oriented Programming (OOP), Design Patterns, Modello di Dominio, UML (Diagrammi di Classe e Sequenza).
* **Metodologia:** Sviluppo Agile (Scrum-based con suddivisione in Sprint), GitHub Flow.
* **DevOps & Automazione:** Pipeline di Continuous Integration (CI) e Continuous Delivery (CI/CD) tramite GitHub Actions.
* **Distribuzione:** Docker e GitHub Container Registry (GHCR).
* **Testing:** Copertura del codice tramite Unit Testing e strumenti di analisi statica.

## 🎮 Come Giocare (Quickstart)

Il modo più rapido per avviare l'applicazione senza dover installare dipendenze locali è utilizzare **Docker**.

Assicurati di avere Docker installato e in esecuzione, apri il terminale e lancia:

```bash
docker run --rm -it ghcr.io/softeng2425-inf-uniba/scacchi-naur:latest