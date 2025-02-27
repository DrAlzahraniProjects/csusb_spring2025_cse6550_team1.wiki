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
The CSUSB Study Podcast Assistant is designed to cater to three primary user classes. Students are the primary users, utilizing the chatbot to seek assistance with podcast content for academic purposes, such as clarifying complex topics or gathering insights for assignments and studies. Faculty and Staff are secondary users, using the system for teaching or research-related activities, such as reviewing content or enhancing course materials. Lastly, System Administrators are responsible for maintaining the server, ensuring the system's security, and managing the overall operation of the application, including handling updates and monitoring performance. Each user class interacts with the system in distinct ways, with specific roles and needs tailored to their responsibilities.
## 2.4 Operating Environment
The CSUSB Study Podcast Assistant will be deployed on the CSUSB CSE department’s web server, ensuring reliable access and performance for all users. The system will operate within a Python environment, utilizing Docker for containerization, which allows for easy deployment, scalability, and environment consistency across different systems. The user interface will be accessed via a web browser, providing a simple and intuitive interaction point for students, faculty, and administrators. On the backend, the system will utilize advanced Natural Language Processing (NLP) techniques to parse the uploaded podcast PDF and generate accurate responses based on the content. Additionally, backend services will manage tasks such as query processing, rate limiting, and citation generation, all running seamlessly within the containerized environment. This setup ensures that the system is both efficient and secure, with the flexibility to scale as needed.
## 2.5 Design and Implementation Constraints
The design and implementation of the CSUSB Study Podcast Assistant are governed by several important constraints to ensure the system operates effectively and efficiently. The File Size Limit restricts users to uploading podcast PDFs that are no larger than 10MB, helping to manage storage capacity and optimize processing time. Additionally, to maintain optimal Server Resources, the system will implement rate-limiting, preventing users from exceeding 10 questions per minute, thus protecting the server from potential overload. Lastly, the Response Time constraint ensures that answers to user queries are provided within 3 seconds, guaranteeing a quick and seamless user experience. These constraints are essential for maintaining system performance, user satisfaction, and overall reliability.
## 2.6 User Documentation
Users of the CSUSB Study Podcast Assistant will be provided with a simple, intuitive interface designed for seamless interaction. The User Documentation will be accessible directly through the web interface, offering detailed, step-by-step instructions on how to upload a podcast PDF and interact with the chatbot. The documentation will guide users through the process, starting from uploading the 10MB podcast PDF to asking questions about the content. It will also explain how users can view the chatbot’s responses, rate answers, and cite relevant sections of the podcast. Additionally, the documentation will include troubleshooting tips, such as handling errors related to exceeding the question rate limit. The goal is to make the system accessible and user-friendly for all users, ensuring they can fully utilize the features without issues.


## 2.7 Assumptions and Dependencies
The CSUSB Study Podcast Assistant relies on several key assumptions and dependencies to function effectively. It is assumed that users will upload correctly formatted PDFs, as improper formatting could cause issues during processing or when querying the content. The system also depends on the server having sufficient resources to handle the volume of user queries, ensuring the chatbot remains responsive and efficient. This includes adequate processing power and storage to manage PDF uploads, execute real-time natural language processing tasks, and handle concurrent user interactions. When these conditions are met, the system is expected to operate optimally, delivering a seamless and efficient user experience.


# 3. External Interface Requirements

## 3.1 User Interfaces
* Users interact with the chatbot through a web-based UI.

* The UI provides options for file upload, conversation viewing, and feedback submission.

* Chat history will be session-based only, with no long-term storage.


## 3.2 Hardware Interfaces
* The backend server must support Docker for containerized deployment.

* Minimum server requirements: 8GB RAM, quad-core CPU, and SSD storage
## 3.3  Communication Interfaces
* WebSockets will be used for real-time chatbot interactions.

* Supports multiple concurrent user sessions.

* HTTPS will be enforced for secure data transmission.

In the CSUSB Study Podcast Assistant, communication between the frontend and backend will be managed through HTTP/S to ensure secure and reliable data transmission. This will facilitate users in uploading podcast PDFs and sending queries to the backend for processing. For real-time chat functionality, WebSockets will be employed, enabling instantaneous two-way communication between users and the chatbot. WebSockets will maintain a persistent connection, allowing the chatbot to deliver responses without requiring page refreshes, thus improving the user experience with immediate feedback. The combination of HTTP/S for secure file uploads and communication, along with WebSockets for real-time interaction, ensures the system operates efficiently and smoothly. These technologies will also enhance the system's performance and scalability, even under heavy user traffic.

# 4. System Features
## 4.1 System Feature 1: Query Answering
* Users can ask follow-up questions about the uploaded document.

* The chatbot generates responses based on direct retrieval from the document’s content.

* Citations from the original text are provided to maintain accuracy.


## 4.2 System Feature 2: Feedback Mechanism
* Users can rate chatbot responses for accuracy and relevance.

* Feedback data is stored and analyzed periodically to improve response quality.

* A reporting system will be available for users to flag incorrect responses.
# 5. Other Nonfunctional Requirements
## 5.1 Performance Requirements
* The system will validate uploaded podcast files to ensure they meet format and content standards.

* Files larger than 10MB will be rejected to maintain performance.

* Rate-limiting will restrict users to 10 questions per minute.

## 5.2 Safety Requirements
* File validation will ensure uploaded documents are properly formatted and contain text-based content.

* Users exceeding query limits will receive an error message prompting them to wait before submitting additional queries.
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