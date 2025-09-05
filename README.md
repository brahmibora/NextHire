
# NextHire – AI-Powered Resume Ranking Tool

## Overview

**NextHire** is a smart recruitment support tool that uses **Large Language Models (LLMs)** and **Natural Language Processing (NLP)** techniques to analyze resumes and match them with job descriptions. The system is designed to help recruiters or students working on hiring-related research by providing **automated scoring, ranking, and analysis of candidates**.

This project was developed as part of a **college-level AI application project**, with a focus on combining **backend development, frontend design, and AI/ML integration**.

---

## Architecture

<p align="center">
  <img src="./assets/architecture.png" alt="Architecture" />
  <br>
  <em>System Architecture</em>
</p>

---

## Key Technologies

* **Backend**: FastAPI, Flask, MongoDB
* **Frontend**: Next.js, TypeScript, TailwindCSS
* **AI/ML**: OpenAI GPT models, LangChain
* **Infrastructure**: Docker, Nginx, GitHub Actions, AWS

---

## Features

### 1. Job Description Analysis

* Extracts key skills and requirements from job descriptions.
* Converts unstructured job postings into structured data.
* Supports multiple languages.

### 2. Resume Analysis

* Processes **PDF** and **Word** resumes.
* Identifies candidate skills, education, and experience.
* Handles resumes in different languages.

### 3. Candidate-Job Matching

* Uses semantic understanding with LLMs for accurate matching.
* Handles many-to-many relationships between resumes and jobs.
* Average processing time: 3–5 seconds.

### 4. Ranking and Feedback

* Generates **match scores** for each candidate.
* Provides **AI-driven feedback** on strengths and gaps.
* Produces a ranked list of candidates based on job fit.

---

## Technical Highlights

* **FastAPI**: Async APIs, automatic docs, Pydantic validation.
* **LangChain**: Custom prompt engineering, structured outputs.
* **OpenAI Models**: Used for structured data extraction and ranking logic.
* **CI/CD**: Docker + GitHub Actions for automated builds and testing.

---

## Getting Started

1. **Clone the Repository**

   ```bash
   git clone https://github.com/vectornguyen76/resume-ranking.git
   ```

2. **Set Up Environment**

   * Configure API key:

     ```bash
     # analysis_service/.env
     OPENAI_API_KEY="your-key"
     ```
   * Configure frontend API URL:

     ```bash
     # frontend/.env.production
     NEXT_PUBLIC_API_URL=http://<your-ip-address>/backend
     ```

3. **Build and Run**

   ```bash
   cd resume-ranking
   docker compose build
   docker compose up
   ```

4. **Access Application**

   * Open your browser and go to:

     ```
     http://your-ip-address
     ```

---

## Development and Testing

* **Linting & Code Quality**: Ruff (Python), ESLint (JS/TS).
* **Testing**: pytest for backend, React Testing Library for frontend.
* **Automation**: Pre-commit hooks + GitHub Actions CI/CD.

---

NextHire demonstrates how AI can make recruitment faster, smarter, and more efficient. It also serves as a great college-level project for learning about full-stack development, AI integration, and modern deployment pipelines.


