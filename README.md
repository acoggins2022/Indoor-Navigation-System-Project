# Indoor Navigation System for Mobility Impaired Individuals

This repository serves as a detailed project summary and architectural overview for my senior engineering design project at Florida Atlantic University, "Turn Unknown Spaces into Familiar Places." The source code is proprietary to the university and cannot be shared publicly.

**Portfolio:** [https://acoggins2022.github.io](https://acoggins2022.github.io) | **Case Study:** [Indoor Navigation System](https://acoggins2022.github.io/project-navigation.html) | **Live Demo:** [Accessible Indoor Pathfinding Visualizer](https://acoggins2022.github.io/playground.html#pathfinder-demo)

---

## Project Overview

This project was a full-stack indoor navigation system developed by a team to assist individuals with mobility impairments in navigating complex indoor environments. The system provided users with accessible routes, avoiding obstacles like stairs and highlighting features such as ramps and elevators.

As the **Backend and Cloud Lead**, I was solely responsible for designing, implementing, and securing the entire cloud-based backend infrastructure on Amazon Web Services (AWS).

---

## My Role & Responsibilities

My primary responsibilities were focused on creating a secure, scalable, and cost-effective backend to support the client-side application.

* **Cloud Architecture:** Designed a serverless architecture on AWS to handle API requests, data storage, and business logic.
* **Database Design:** Engineered the relational and spatial database schema in **PostgreSQL with PostGIS** to efficiently store and query building layouts, points of interest (POIs), user data, and accessible pathways.
* **API Development:** Developed a comprehensive REST API using Python and the Flask framework to serve as the communication layer between the frontend application and the backend database.
* **Security Implementation:** Integrated security best practices throughout the development lifecycle, focusing on network isolation, access control, and data protection.

---

## Database Schema (ER Diagram)

![Entity-Relationship diagram for the Indoor Navigation System PostgreSQL/PostGIS database](./assets/ER-Diagram.png)

---

## Technical Architecture & Security Considerations

The backend was designed with a security-first approach, ensuring that the infrastructure was protected from common threats and that data was handled responsibly.

### Secure Cloud Architecture

The backend database and VPC-connected compute components were built within a custom **Amazon VPC (Virtual Private Cloud)** to create a logically isolated section of the AWS cloud.

* **Database Tier:** The **PostgreSQL / PostGIS** database was deployed on **AWS RDS (Relational Database Service)**. Crucially, it was placed within a **private subnet**, making it completely inaccessible from the public internet. This prevented direct database attacks and unauthorized access.
* **Application Tier:** The Python/Flask REST API was deployed as a serverless function using **AWS Lambda** configured with VPC access to communicate privately with RDS, allowing automatic scaling and reduced operational overhead.
* **API Exposure:** **Amazon API Gateway**—a regional AWS managed service outside the VPC—served as the public-facing HTTPS entry point for all API requests. It acted as a secure front door, handling traffic management and authentication before invoking Lambda.

### Security Implementation Details

Security was not an afterthought but a core design principle.

* **Network Isolation:** Only Amazon API Gateway was publicly exposed as a regional managed entry point outside the VPC, routing authorized requests to the VPC-connected Lambda tier while keeping the critical PostgreSQL/PostGIS RDS database isolated inside a private subnet with no direct internet access.
* **Principle of Least Privilege:** I implemented strict access control using **AWS IAM (Identity and Access Management)**. A specific IAM role was created for the Lambda function with a granular policy attached. This policy only granted the function the exact permissions needed to interact with our specific RDS database instance and nothing more, drastically reducing the potential impact of a compromised application layer.
* **Data Protection:** All data stored in the RDS database and in transit between API Gateway, Lambda, and RDS was encrypted using AWS's built-in encryption services.

---

## Technologies Used

* **Cloud Provider:** Amazon Web Services (AWS)
* **Core AWS Services:** VPC, RDS, Lambda, API Gateway, IAM, S3
* **Backend Language:** Python
* **API Framework:** Flask
* **Database:** PostgreSQL, PostGIS
* **Development Concepts:** REST API Design, Serverless Architecture, Cloud Security, Database Normalization, SDLC
