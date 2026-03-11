# Resume Copilot

Resume Copilot is an AI-powered platform that helps users optimize their resumes for specific job descriptions. It provides job matching, ATS score improvement, interview question generation, salary prediction, and AI-based resume tailoring using a microservices architecture.

## Features

- Upload resume in PDF/DOCX format
- Parse and extract resume text
- Upload or paste job description
- Match resume against job description
- Detect missing skills and keywords
- Generate AI-based tailored resume
- Compare original vs optimized resume
- Calculate ATS score before and after optimization
- Generate interview questions
- Predict salary range
- Download tailored resume

## Tech Stack

### Backend
- Java 17
- Spring Boot
- Spring Cloud Gateway
- Spring Security
- Spring Kafka
- Spring Data JPA

### AI / NLP
- OpenAI / HuggingFace
- LangChain4j / Spring AI
- Sentence Transformers

### Data
- PostgreSQL
- Elasticsearch
- Redis
- S3 / MinIO

### Frontend
- React
- Tailwind CSS

### DevOps
- Docker
- Kubernetes
- GitHub Actions

## Microservices

- api-gateway
- user-service
- resume-service
- job-service
- ai-matching-service
- resume-tailoring-service
- notification-service

## Architecture

Frontend → API Gateway → Microservices → DB / Kafka / AI Provider / Search / File Storage

## Event Flow 

- resume_uploaded
- jd_uploaded
- match_score_generated
- resume_tailoring_requested
- resume_tailored
- ats_score_updated
- interview_questions_generated

## Running Locally

### Prerequisites
- Java 17
- Maven
- Docker
- Docker Compose
- Node.js
- PostgreSQL
- Kafka
- Elasticsearch

### Steps
1. Clone the repository
2. Start infrastructure using Docker Compose
3. Start all Spring Boot services
4. Start frontend
5. Open browser and use the platform

## Future Enhancements

- Mock interview bot
- LinkedIn profile analysis
- Multi-language resume support
- recruiter dashboard
- job application tracking