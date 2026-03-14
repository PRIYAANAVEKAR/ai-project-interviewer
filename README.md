# AI Project Interviewer 

## Overview

AI Project Interviewer is a smart system that listens to a student's project presentation, analyzes screen content and speech, and automatically generates technical interview questions.

The system simulates a real technical interview by evaluating the presenter’s understanding of their project.

## Problem Statement

Students often present projects but are not evaluated on their deeper understanding. This system solves that by acting as an AI interviewer.

## Features

* OCR-based slide analysis
* Speech-to-text transcription
* Adaptive interview question generation
* Follow-up questions
* Real-time evaluation and scoring

## System Workflow

1. Student starts project presentation.
2. Screen content is captured and analyzed using OCR.
3. Speech is converted to text using speech-to-text.
4. AI analyzes the project context.
5. System generates technical interview questions.
6. Student answers questions.
7. AI evaluates responses and produces a score.

## Tech Stack

Frontend:

* HTML
* CSS
* JavaScript

Backend:

* Python
* FastAPI

AI Components:

* OCR (Tesseract)
* Speech-to-text
* AI question generation

## Project Structure

ai-project-interviewer
│
├── backend
│   ├── main.py
│   ├── question_generator.py
│   ├── evaluator.py
│
├── frontend
│   ├── index.html
│   ├── app.js
│   └── styles.css

## Evaluation Metrics

The system scores students based on:

* Technical Depth
* Clarity of Explanation
* Originality
* Implementation Understanding

## Example Output

Technical Depth: 8/10
Clarity: 7/10
