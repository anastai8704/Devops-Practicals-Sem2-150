# DevOps Lab | Cloud Computing Practicals

![DevOps](https://img.shields.io/badge/DevOps-Fundamentals-15803D?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-Hands--on-2496ED?style=flat-square&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-Practicals-3776AB?style=flat-square&logo=python&logoColor=white)

A collection of MCA academic exercises exploring cloud computing, scripting, GitHub operations, containerization and CI/CD fundamentals.

## Practical index

| Location | Focus |
| --- | --- |
| [Pr3](Pr3/) | Python number and pattern exercises |
| [Pr4](Pr4/) | Python programming exercises |
| [Pr6](Pr6/) | Containerizing a Python script with Docker |
| [Practical 8](practical_8_A_150/) | Basic HTML, CSS and JavaScript application |
| [Jenkins demo — Practical 10](jenkins-demo-Pr10/) | Jenkins and Docker CI/CD demonstration |
| [Python dependency list](requirementsP5.txt) | Academic Python dependencies |

## Run the Docker exercise

With Docker installed, run these commands from the repository root:

```bash
cd Pr6
docker build -t devops-python-demo .
docker run --rm devops-python-demo
```

Expected output: `Practical 6: Docker container is running successfully!`

The Jenkins demo documents a basic build and deployment flow. This repository represents foundational learning, not a production DevOps deployment. Commands have not been independently executed.

## Academic information

- **Student:** Anas Tai
- **Institution:** Uka Tarsadia University — SRIMCA
- **Subject:** Cloud Computing with DevOps (Set A)
- **Scope:** Academic practicals; original exercises, university assets and previous commits are retained.

[University logo](imagesP5/utu_logo.png) · [Department logo](imagesP5/srimca_logo.png)
