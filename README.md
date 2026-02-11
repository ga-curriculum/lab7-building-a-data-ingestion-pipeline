# Lab: Building a Data Ingestion Pipeline

## Lab Overview

In this lab, you will build a basic data ingestion pipeline that captures user input from an AI application and stores it for future analysis or model improvement. You’ll use Node.js for the backend and LangChain to structure and process the incoming data.

By the end of the lab, you will understand how user interactions can be logged, structured, and prepared for downstream tasks like fine-tuning, evaluation, or analytics.

---

## Learning Objectives

By completing this lab, students will be able to:

* Explain what a data ingestion pipeline is in the context of AI systems
* Capture and validate user input in a Node.js application
* Use LangChain to structure and process incoming data
* Persist ingested data in a simple storage layer (JSON file or in-memory store)
* Describe how collected data can support model improvement workflows

---

## Prerequisites

Students should already be comfortable with:

* JavaScript fundamentals
* Running a Node.js project
* Basic understanding of APIs
* Familiarity with AI prompts and responses (from previous labs)

---

## Tools & Technologies

* **Node.js**
* **LangChain (JavaScript)**
* Optional: Express.js (recommended for simplicity)

---

## Scenario

You’re building an AI-powered web app. Every time a user submits a prompt, you want to log that input, along with metadata, so it can later be reviewed for:

* Prompt quality analysis
* Fine-tuning datasets
* Feedback loops

Your task is to build a small ingestion pipeline that captures and stores this data in a structured way.

---

## Lab Tasks

### Part 1: Project Setup

1. Create a new Node.js project:

   ```bash
   mkdir data-ingestion-lab
   cd data-ingestion-lab
   npm init -y
   ```

2. Install dependencies:

   ```bash
   npm install langchain express
   ```

3. Create a basic project structure:

   ```text
   ├── index.js
   ├── ingest/
   │   └── ingestionPipeline.js
   └── data/
       └── interactions.json
   ```

---

### Part 2: Accept User Input

1. Set up a minimal Express server.

2. Create a `POST /ingest` endpoint that accepts:

   * `userId`
   * `prompt`
   * `timestamp` (auto-generated if missing)

3. Validate the request:

   * Reject empty prompts
   * Ensure `userId` exists

**Checkpoint:** Sending a POST request returns a success response.

---

### Part 3: Build the Ingestion Pipeline with LangChain (20 minutes)

1. In `ingestionPipeline.js`, use LangChain to:

   * Wrap user input into a structured document
   * Add metadata (userId, timestamp, source)

   Example concepts to introduce:

   * `Document`
   * Metadata fields
   * Simple preprocessing (trimming, lowercasing, etc.)

2. Return the structured document to the server.

3. In the route handler:

   * Pass user input through the ingestion pipeline
   * Prepare it for storage

**Checkpoint:** Console log shows structured LangChain documents.

---

### Part 4: Store the Data

1. Append each ingested interaction to `data/interactions.json`

   * Store as an array of objects
   * Ensure data is readable and structured

2. Include:

   * Raw user input
   * Processed content
   * Metadata

3. Restart the server and ingest multiple entries.

**Checkpoint:** `interactions.json` contains multiple user records.

---

### Part 5: Reflection & Discussion

Discuss as a group or answer in writing:

* Why is structured data important for AI systems?
* How could this data be used for:

  * Fine-tuning?
  * Prompt evaluation?
  * User behavior analysis?
* What privacy or ethical concerns arise when storing user input?

---

## Deliverables

Students should submit:

* A working Node.js project
* A functioning `/ingest` endpoint
* A populated `interactions.json` file
* Brief written answers to the reflection questions
