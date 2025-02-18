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
[Other Requirements](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#other-requirements)  
[Appendices](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1/wiki/SRS-Documentation#appendices)  
# 1. Introduction
 This Software Requirements Specification (SRS) document describes the requirements and specifications for the CSUSB Study Podcast Assistant is an AI chatbot designed to help students and faculty interact with CSUSB study podcasts. Users can upload podcast PDFs, and the assistant generates relevant answers to their queries in under three seconds. It uses AI to process the content, provides citations, and allows users to rate responses. The system also implements rate-limiting to manage server resources. Built with Python and Docker, this tool enhances the learning experience by offering quick, accurate answers to podcast-related questions.
## 1.1 Purpose
The CSUSB Study Podcast Assistant is an AI-powered chatbot designed to help students, faculty, and staff at CSUSB interact more effectively with study podcasts offered by the university. The system enables users to upload podcasts in PDF format, which could include transcripts, summaries, or notes from the podcast. Once the PDF is uploaded, the chatbot uses natural language processing and AI models to understand the content and generate responses to user queries in real-time. This tool aims to enhance the learning experience by making podcast content more interactive and accessible. Users can ask specific questions about the podcast, and the chatbot will provide accurate, context-aware answers, allowing for a more dynamic and efficient review of the material

## 1.2 Document Conventions

The document follows specific conventions for clarity and ease of understanding. Text in bold is used to highlight key system components or important concepts, while italics are employed for instructions or suggestions aimed at the reader. Enumerated lists are utilized to break down steps or key points in a structured and organized manner. Additionally, hyperlinks are included throughout the document to provide external references or tools related to the system, offering further context or resources as needed. These conventions ensure a clear, consistent reading experience for all audiences.

## 1.3 Intended Audience and Reading Suggestions
This document is intended for developers, system architects, and project managers involved in the development and deployment of the CSUSB Study Podcast Assistant. The content is structured to guide readers through the system requirements, design considerations, and implementation details. Developers should familiarize themselves with both the technical and non-technical sections to ensure alignment throughout the project lifecycle.

## 1.4 Product Scope
The CSUSB Study Podcast Assistant will allow users to upload one podcast PDF (max 10MB) and interact with it through the AI chatbot. It will offer real-time query responses, with the system ensuring answers are provided in under 3 seconds. The application will feature rate-limiting to avoid server overload and will be integrated with the CSUSB CSE department server. It will also include feedback mechanisms, like response ratings, to assess the accuracy and usefulness of the answers.
## 1.5 References
The references for the CSUSB Study Podcast Assistant project include several important resources and tools. For text parsing and processing, general guides on **Natural Language Processing (NLP)** methods and techniques will be utilized to interpret and extract meaningful data from the podcast content. The project will leverage Python libraries such as **LangChain** for language model development, **FAISS** for efficient similarity searches, and **Streamlit** for creating the interactive user interface. Additionally, **Generative AI models** like **OpenAI’s GPT** will be employed for answering user queries, providing responses based on the parsed podcast content, and ensuring accuracy in communication.
# 2. Overall Description
## 2.1 Product Perspective
The CSUSB Study Podcast Assistant is an AI-driven chatbot that uses NLP and generative models to assist with CSUSB podcast content. It integrates with the CSUSB web server, where users can upload a podcast PDF and interact with the content in real-time. This tool will improve the learning experience by providing quick access to key information from podcasts, which otherwise may require lengthy manual review.
## 2.2 Product Features
The CSUSB Study Podcast Assistant offers several key features to enhance user interaction. Users can upload a podcast PDF with a size limit of 10MB, which is then processed by the system. The chatbot responds to questions based on the content of the uploaded podcast, providing accurate and contextually relevant answers. Each response includes citations to ensure proper referencing, and users are given the ability to rate answers as correct or incorrect, helping to assess the accuracy of the system. To prevent system overload, a rate limiting feature is implemented, allowing users to ask a maximum of 10 questions per minute. The system is designed to provide answers in under 3 seconds, ensuring a fast and efficient user experience.
## 2.3 User Classes and Characteristics
The CSUSB Study Podcast Assistant is designed to cater to three primary user classes. **Students** are the primary users, utilizing the chatbot to seek assistance with podcast content for academic purposes, such as clarifying complex topics or gathering insights for assignments and studies. **Faculty and Staff** are secondary users, using the system for teaching or research-related activities, such as reviewing content or enhancing course materials. Lastly, **System Administrators** are responsible for maintaining the server, ensuring the system's security, and managing the overall operation of the application, including handling updates and monitoring performance. Each user class interacts with the system in distinct ways, with specific roles and needs tailored to their responsibilities.
## 2.4 Operating Environment
The CSUSB Study Podcast Assistant will be deployed on the CSUSB CSE department’s web server, ensuring reliable access and performance for all users. The system will operate within a Python environment, utilizing Docker for containerization, which allows for easy deployment, scalability, and environment consistency across different systems. The user interface will be accessed via a web browser, providing a simple and intuitive interaction point for students, faculty, and administrators. On the backend, the system will utilize advanced Natural Language Processing (NLP) techniques to parse the uploaded podcast PDF and generate accurate responses based on the content. Additionally, backend services will manage tasks such as query processing, rate limiting, and citation generation, all running seamlessly within the containerized environment. This setup ensures that the system is both efficient and secure, with the flexibility to scale as needed.
## 2.5 Design and Implementation Constraints
The design and implementation of the CSUSB Study Podcast Assistant are governed by several important constraints to ensure the system operates effectively and efficiently. The **File Size Limit** restricts users to uploading podcast PDFs that are no larger than 10MB, helping to manage storage capacity and optimize processing time. Additionally, to maintain optimal **Server Resources**, the system will implement rate-limiting, preventing users from exceeding 10 questions per minute, thus protecting the server from potential overload. Lastly, the **Response Time** constraint ensures that answers to user queries are provided within 3 seconds, guaranteeing a quick and seamless user experience. These constraints are essential for maintaining system performance, user satisfaction, and overall reliability.
## 2.6 User Documentation
Users of the CSUSB Study Podcast Assistant will be provided with a straightforward and user-friendly interface for easy interaction. The **User Documentation** will be readily available on the web interface, offering step-by-step guidance on how to upload a podcast PDF and engage with the chatbot. Instructions will cover the entire process, starting from uploading the PDF file (with the 10MB size limit) to asking questions related to the podcast content. Additionally, the documentation will explain how users can view the chatbot’s responses, rate the answers, and cite the relevant sections from the podcast. There will also be clear information on how to navigate the interface and what to do in case of errors, such as exceeding the rate limit for questions. The goal of the documentation is to make the system accessible to all users, ensuring they can efficiently use the features without encountering difficulties.
## 2.7 Assumptions and Dependencies
The CSUSB Study Podcast Assistant operates under several assumptions and dependencies that ensure its functionality. It is assumed that users will upload a **correctly formatted PDF** containing the podcast content, as improper formatting could lead to errors during the processing and querying phases. Additionally, the system depends on the **server having adequate resources** to handle the volume of user queries and ensure the chatbot remains responsive. This includes sufficient processing power and storage to manage PDF uploads and execute natural language processing tasks in real time. If these conditions are met, the system will function optimally, providing a seamless user experience.
# 3. External Interface Requirements

## 3.1 User Interfaces
The user interface of the CSUSB Study Podcast Assistant will be designed to provide an intuitive and seamless experience for users. It will feature a **file upload button** that allows users to easily upload their podcast PDFs, with clear instructions on acceptable file formats and size limits. Once the PDF is uploaded, users can interact with the chatbot through a **chatbox interface**, where they can enter their questions related to the podcast content. The system will then display the answers in a **response area**, providing users with clear and concise responses. In addition, users will have the option to rate the answers as correct or incorrect, enhancing the system’s accuracy and feedback mechanism. The interface will be clean and user-friendly, ensuring ease of use for all participants.
## 3.2 Hardware Interfaces
The CSUSB Study Podcast Assistant will operate on the **CSUSB CSE department's web server**, which provides the necessary hardware infrastructure to support the application. The server will be responsible for hosting the system and must be capable of handling the resource demands of the chatbot, including processing uploaded podcast PDFs and executing the necessary backend processes. The server hardware must be configured to support **Docker containers** for easy deployment and scalability, as well as the **Python environment** required for running the chatbot’s natural language processing (NLP) tasks. This hardware setup ensures that the system can handle multiple users efficiently while maintaining responsiveness and performance.
## 3.3 Software Interfaces
The CSUSB Study Podcast Assistant relies on several software interfaces to function efficiently. **Python** serves as the core programming language for backend development, enabling the implementation of AI models, query handling, and data processing. **Streamlit** is used to create the interactive user interface, providing a seamless experience for users to upload PDFs and interact with the chatbot. To ensure portability and consistent deployment across different environments, **Docker** is used for containerization, allowing the application to be packaged and run reliably on the server. Additionally, **NLP libraries** such as **LangChain** and **FAISS** are leveraged for advanced text parsing, processing the podcast content, and handling user queries based on the information in the uploaded PDFs. Together, these software components form the backbone of the system, enabling smooth operation and effective interaction with users.