# Software Requirements Specifications

for

SE CSUSB Study Podcast Assistant

Prepared by

Name: Dhondeti, Sharukh Kumar([sharukhkumar.dhondeti5956@coyote.csusb.edu](mailto:sharukhkumar.dhondeti5956@coyote.csusb.edu))

Group Name: [csusb_spring2025_cse6550_team1](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1)

Instructor: [Dr. Alzahrani, Nabeel](https://www.csusb.edu/faculty/nabeel-alzahrani)

Course: CSE 6550: Software Engineer Concepts Spring 2025

## Table of Contents
 1. [Introduction](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#introduction)  
    1.1 [Purpose](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#purpose)  
    1.2 [Document Conventions](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#document-conventions)  
    1.3 [Intended Audience and Reading Suggestions](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#intended-audience-and-reading-suggestions)  
1.4 [Product Scope](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#product-scope)   
1.5 [References](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#references)  
2. [Overall Description](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#overall-description)  
2.1 [Product Perspective](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#product-perspective)  
2.2 [Product Features](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#product-features)  
2.3 [User Classes and Characteristics](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#user-classes-and-characteristics)  
2.4 [Operating Environment](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#operating-environment)  
2.5 [Design and Implementation Constraints](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team4/wiki/SRS-Documentation#design-and-implementation-constraints)  
2.6 [User Documentation](https://github.com/DrAlzahraniProjects/csusb_fall2024_spring2025_team1/wiki/SRS-Documentation#user-documentation)  
2.7 [Assumptions and Dependencies](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#assumptions-and-dependencies)  
3. [External Interface Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#external-interface-requirements)  
3.1 [User Interfaces](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#user-interfaces)  
3.2 [Hardware Interfaces](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#hardware-interfaces)  
3.3 [Software Interfaces](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#software-interfaces)  
3.4 [Communication Interfaces](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#communication-interfaces)  
4. [System Features](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#system-features)  
4.1 [System Feature 1: Query Answering](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#system-feature-1-query-answering)  
4.2 [System Feature 2: Feedback Mechanism](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#system-feature-2-feedback-mechanism)  
5. [Other Nonfunctional Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#other-nonfunctional-requirements)  
5.1 [Performance Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#performance-requirements)  
5.2 [Safety Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#safety-requirements)  
5.3 [Security Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#security-requirements)  
5.4 [Software Quality Attributes](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#software-quality-attributes)  
6.[Other Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#other-requirements)  
7.[Appendices](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#appendices)  
# 1. Introduction
This Software Requirements Specification (SRS) document defines the requirements and specifications for the CSUSB Study Podcast Assistant, an AI-powered tool designed to transform PDF documents (e.g., research papers, textbooks) into an interactive, oral conversation between two AI agents—Alpha and Beta. The system allows users to upload PDFs of academic content, generating dynamic discussions about the document’s material, which helps students and faculty engage with the content in a conversational format. By integrating AI, it allows for real-time query answering, providing citations, and maintaining efficient server performance. Built using Python, Docker, and cutting-edge technologies, this tool aims to enhance academic learning by facilitating quick and easy interactions with study materials.
## 1.1 Purpose
This document outlines the functional and non-functional requirements for the CSUSB Study Podcast Assistant, an AI-driven tool that allows students and faculty to engage with academic study materials in a conversational format. The primary objective of the system is to upload a research paper, chapter, or textbook section in PDF format, then generate an interactive conversation between two AI agents (Alpha and Beta) based on the content of the uploaded file. Users can query the system, receive accurate and prompt answers, and cite references from the document, all within a seamless, user-friendly interface.
## 1.2 Document Conventions
* Bold text: Emphasizes key terms and definitions (e.g., “AI Agent,” “PDF Upload”).

* Italicized text: Used for emphasis on key points or phrases.

* Diagrams (e.g., system flow diagrams, architecture diagrams) will be incorporated into relevant sections to visually represent system interactions.


## 1.3 Intended Audience and Reading Suggestions

* This document is intended for:

* Developers responsible for implementing the backend services and chatbot functionality.

* CSUSB students and faculty who will utilize the tool to interact with academic materials in a conversational format.

* System Administrators who will oversee server deployment, ensure security, and manage system performance.



## 1.4 Product Scope

* The CSUSB Study Podcast Assistant allows users to:

* Upload a PDF file (up to 10MB) containing study material.

* Generate a dynamic conversation between two AI agents (Alpha and Beta) based on the document’s content.

* Ask follow-up questions about the material, receiving real-time, AI-generated answers.

* Provide citations from the original PDF content in the responses for academic reference.

* Rate responses and provide feedback to enhance system performance and chatbot accuracy.

The system is designed for deployment within CSUSB’s internal infrastructure, with user authentication and rate-limiting mechanisms to ensure efficient use and prevent server overload.




## 1.5 References
* The CSUSB Study Podcast Assistant integrates the following technologies:

* Python: Core language for backend logic and AI functionality.
* LangChain: A framework for handling document processing and transforming PDF content into query-answerable formats.
* FAISS: For similarity search and efficient document retrieval.
* OpenAI’s GPT: To generate conversational responses based on the PDF content.
* Streamlit: Framework used to create the user interface
* Docker: Containerization for deployment consistency.

# 2. Overall Description
## 2.1 Product Perspective
The CSUSB Study Podcast Assistant is an interactive, AI-driven application designed to provide a conversational way for students and faculty to engage with study materials. By processing PDF documents, the system generates oral dialogues between two agents, Alpha and Beta, who discuss key concepts, answer user queries, and provide academic references. The system operates within CSUSB’s CSE infrastructure and is designed for seamless interaction through a web interface.

## 2.2 Product Features
* PDF Upload: Users can upload a single PDF file (up to 10MB).
* Conversation Generation: Alpha and Beta generate an oral conversation based on the document’s content.
* Interactive Query System: Users can ask follow-up questions and receive contextually relevant answers.
* Citations: Responses will include citations to the relevant sections of the document.
* Feedback Mechanism: Users can rate responses for accuracy and relevance to improve the system’s performance.

## 2.3 User Classes and Characteristics
The system serves three distinct user groups:

* Students: The primary users who will interact with the system to clarify study material, get insights for assignments, or better understand research topics.
* Faculty and Staff: Secondary users who utilize the system for teaching, research, or content creation purposes. They can use the assistant to generate content summaries or enhance lectures.
* System Administrators: Responsible for maintaining the backend infrastructure, managing server health, performing security updates, and monitoring system performance.
## 2.4 Operating Environment
The CSUSB Study Podcast Assistant will be hosted on CSUSB’s CSE department web servers. It will operate in a Python-based backend within Docker containers to provide scalability, security, and reliability. The web interface will be accessible through standard web browsers, and the system will use Natural Language Processing (NLP) to analyze and process uploaded PDFs and generate real-time answers based on the content.

## 2.5 Design and Implementation Constraints
* Key constraints for system operation:

 * File Size Limit: Each uploaded PDF must be under 10MB to ensure efficient processing.
 * Rate-Limiting: To prevent server overload, users are limited to 10 queries per minute.
 * Response Time: The system must generate responses within 3 seconds to maintain a fast, responsive user experience.
## 2.6 User Documentation
The system will include user-friendly documentation that will be accessible through the web interface. This will cover:

* Uploading PDFs: Step-by-step instructions for uploading study material.
* Interacting with the Chatbot: How to ask questions and interact with the conversational agents (Alpha and Beta).
* Feedback Mechanism: How users can rate the quality of responses and submit feedback for improvement.
* Troubleshooting: Guidance for resolving common issues such as exceeding rate limits or file upload errors.



## 2.7 Assumptions and Dependencies
* PDF Formatting: It is assumed that users will upload correctly formatted PDF files, with clear, readable text.
* Server Resources: The system assumes that the hosting servers will have sufficient resources (e.g., processing power, RAM) to manage concurrent users and process large PDFs.
* Network Stability: A stable internet connection is required for seamless interaction with the system.


# 3. External Interface Requirements

## 3.1 User Interfaces
* Web-based Interface: The system will feature an intuitive user interface that allows users to upload PDFs, ask questions, view responses, and provide feedback.
* Conversation Display: Responses generated by Alpha and Beta will be shown in a chat-like format for easy interaction.
# Fig. 1: Low-Fidelity Diagram for CSUSB Study Podcast Assistant


![Screenshot (255)](https://github.com/user-attachments/assets/20f0eff4-594e-47fb-92a8-cf62bc28bb52)


## 3.2 Hardware Interfaces
* Backend Server: Minimum requirements: 8GB RAM, quad-core CPU, SSD storage, and Docker support for containerized deployment.
## 3.3  Communication Interfaces
* WebSockets: For real-time communication between the user interface and backend system.
* HTTPS: All data transmission between users and the server will be encrypted using HTTPS for security.

# 4. System Features
## 4.1 System Feature 1: Query Answering
* Functionality: Users can input follow-up questions about the uploaded PDF content.
* Response Generation: The system will use AI (GPT) to generate responses based on the document's content.
* Citations: Each response will include citations to relevant sections of the document to maintain academic integrity.


## 4.2 System Feature 2: Feedback Mechanism
* Rating System: Users will be able to rate responses based on accuracy and relevance.
* Data Collection: Feedback will be collected to improve response quality and enhance the user experience.
# Fig. 2: Architecture Diagram
![Architecture Diagram(SE)](https://github.com/user-attachments/assets/1d9351c3-9f43-4a5a-9cf3-291ca03e6781)
# 5. Other Nonfunctional Requirements
## 5.1 Performance Requirements
* File Validation: Uploaded PDFs must meet content and format standards.
* Rate Limiting: Users are allowed up to 10 queries per minute to prevent overload.
* Response Time: The system will provide answers to user queries in under 3 seconds.

## 5.2 Safety Requirements
* Encryption: All user communications will be encrypted using HTTPS.
* User Authentication: Internal users (CSUSB students/faculty) may be required to authenticate.
* DoS Protection: The system will implement IP-based rate limiting and automated blocking of suspicious traffic.
## 5.3 Security Requirement
* All communications will be encrypted using HTTPS.

* User authentication may be required for CSUSB students.

* DoS protection will be implemented through IP-based rate-limiting and automated blocking of suspicious traffic.

* Uploaded files will be scanned for potential security risks.
## 5.4 Software Quality Attributes
* Scalability: The system will accommodate increasing users and queries without performance degradation.

* Reliability: Chatbot responses must be accurate and contextually relevant.

* Usability: The UI will be user-friendly and accessible for students and faculty.


# 6. Other Requirements
Future updates will focus on maintaining the system's core objectives, including fast response times, security, and accessibility. Enhancements will ensure that queries continue to be answered in under 3 seconds and address emerging security threats. Updates will prioritize user data protection and ensure the system remains secure. Accessibility will be considered to ensure ease of use for all users, regardless of technical expertise. All updates will be carefully tested and documented to ensure smooth integration with the existing system.
# 7. Appendices
## **Appendix A: Glossary**
* AI Agent: The chatbot entities (Alpha and Beta) that generate discussions.

* Rate-Limiting: A security feature that limits the number of user requests to prevent abuse.

* WebSocket: A protocol enabling real-time communication between the frontend and backend.

* Retrieval-Augmented Generation (RAG): A technique combining document retrieval and AI responses to provide accurate answers.

* LangChain: A framework for building applications with large language models.

* Docker: A platform for containerizing the chatbot application.

* Streamlit: A Python framework for creating the interactive user interface.

* FAISS: A library for efficient similarity search.

## **Appendix B: Analysis Models**
* Regular security audits will be conducted using Burp Suite, ZAP, and Docker Scout.

* Performance testing will ensure the chatbot can efficiently handle concurrent users.

* The system will implement NeMo Guardrails to enforce safety and interaction rules, preventing inappropriate responses.

This document ensures a clear, structured, and concise overview of the CSUSB Study Podcast Assistant. Future updates will focus on improving AI response quality, security, and scalability to enhance user experience.


## **Appendix C: Project Data**

* The CSUSB Study Podcast Assistant tracks several key performance metrics to ensure optimal system operation and a positive user experience:

   * Chatbot Response Time: Ensures responses are generated in under 3 seconds.

   * Concurrent Users: Supports up to 100 simultaneous users without performance issues.

   * Feedback Rating: Gathers user opinions on chatbot accuracy and relevance.

   * DoS Protection: Limits users to 10 queries per minute to prevent overload.

   * Citation List: Stores references to research papers used by the chatbot.

   * User Engagement: Tracks interactions and satisfaction to optimize system performance.

This document ensures a clear, structured, and concise overview of the CSUSB Study Podcast Assistant. Future updates will focus on improving AI response quality, security, and scalability to enhance user experience