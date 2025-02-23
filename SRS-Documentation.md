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
 This Software Requirements Specification (SRS) document describes the requirements and specifications for the CSUSB Study Podcast Assistant is an AI chatbot designed to help students and faculty interact with CSUSB study podcasts. Users can upload podcast PDFs, and the assistant generates relevant answers to their queries in under three seconds. It uses AI to process the content, provides citations, and allows users to rate responses. The system also implements rate-limiting to manage server resources. Built with Python and Docker, this tool enhances the learning experience by offering quick, accurate answers to podcast-related questions.
## 1.1 Purpose
This Software Requirements Specification (SRS) document describes the requirements and specifications for the CSUSB Study Podcast Assistant, an AI chatbot designed to help students interact with study materials in a conversational format. The chatbot enables users to upload a research paper or textbook chapter in PDF format, generating a discussion between two AI agents (Alpha and Beta) based on the document’s content.

## 1.2 Document Conventions
* Bold text highlights key terms and definitions

* Italicized text is used for emphasis

* System flow diagrams and architecture diagrams will be included in relevant sections


## 1.3 Intended Audience and Reading Suggestions

* This document is intended for:

    * Developers implementing the chatbot and backend services

    * CSUSB faculty and students who will use the chatbot

    * System administrators managing server deployment



## 1.4 Product Scope

* The CSUSB Study Podcast Assistant enables users to:

     * Upload a single PDF file (up to 10MB) for analysis

     * Generate a simulated conversation between two AI agents discussing the document’s content

     * Ask follow-up questions based on the conversation

     * Receive citations from the original text in responses

     * Provide feedback on chatbot accuracy and usability

The system is designed for integration with CSUSB’s CSE servers, ensuring accessibility for CSUSB students. Authentication may be required for internal university use. Rate-limiting will be implemented to prevent system overload and abuse


## 1.5 References
The references for the CSUSB Study Podcast Assistant project include several key resources and tools. To facilitate text parsing and processing, the project will rely on general guides on Natural Language Processing (NLP) methods and techniques to extract meaningful data from the podcast content. The project will utilize Python libraries such as LangChain for developing the language model, FAISS for performing efficient similarity searches, and Streamlit for building the interactive user interface. Additionally, Generative AI models, such as OpenAI's GPT, will be used to answer user queries by providing responses based on the parsed podcast content, ensuring accurate and context-aware communication.
# 2. Overall Description
## 2.1 Product Perspective
* Users can ask follow-up questions about the uploaded document.

* The chatbot generates responses based on direct retrieval from the document’s content.

* Citations from the original text are provided to maintain accuracy.

## 2.2 Feedback Mechanism
* Users can rate chatbot responses for accuracy and relevance.

* Feedback data is stored and analyzed periodically to improve response quality.

* A reporting system will be available for users to flag incorrect responses.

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
The Query Answering feature of the CSUSB Study Podcast Assistant enables users to ask questions about the content of the uploaded podcast. After a user uploads a podcast in PDF format (with a maximum size of 10MB), the system processes and parses the content using advanced natural language processing techniques. The chatbot then generates contextually accurate answers based on the parsed data, ensuring that responses are directly tied to the podcast content. This process is optimized to provide answers in less than 3 seconds, ensuring a fast and seamless user experience. The Query Answering feature is a critical tool for enhancing the learning experience, offering users quick, accurate responses to their inquiries about the study podcast.


## 4.2 System Feature 2: Feedback Mechanism
 Feedback Mechanism feature is very well written. It clearly explains the functionality and importance of the feedback system for the CSUSB Study Podcast Assistant. The structure is logical, and it highlights how user feedback helps improve the system over time.Since you're working on this project, the description effectively communicates the role of this feature in enhancing the chatbot's performance. If you'd like, you can further specify how the feedback is processed (e.g., stored, analyzed, or used for model updates) or mention how the feedback mechanism integrates with the overall system architecture, but otherwise, this version is solid.
# 5. Other Nonfunctional Requirements
## 5.1 Performance Requirements
The system will validate uploaded podcast files to ensure they meet format and content standards, checking for proper PDF structure and relevant text data. Files larger than 10MB will be rejected to maintain performance. Additionally, rate-limiting will be implemented to prevent overload, restricting users to 10 questions per minute. If the limit is exceeded, users will receive an error message prompting them to wait before asking more questions. These measures ensure system stability, data integrity, and fair usage.

## 5.2 Safety Requirements
The system will implement robust checks to ensure that uploaded files meet the necessary content and format requirements before they are accepted. Each file will undergo a validation process to verify that it is in the correct PDF format and does not contain any non-textual content, such as images or corrupted data, that could disrupt the chatbot’s ability to process the information. Additionally, files exceeding the 10MB size limit will be automatically rejected to prevent overloading the system’s storage capacity. To maintain system stability and prevent overload, rate-limiting will also be enforced. Users will be limited to a maximum of 10 questions per minute, ensuring fair usage and allowing the system to handle multiple users simultaneously without degradation in performance. If a user exceeds this limit, an error message will prompt them to wait before submitting more queries. These measures ensure that the system remains efficient, secure, and responsive at all times.

## 5.3 Security Requirement
* All communications will be encrypted using HTTPS.

* User authentication may be required for CSUSB students.

* DoS protection will be implemented through IP-based rate-limiting and automated blocking of suspicious traffic.

* Uploaded files will be scanned for potential security risks.
## 5.4 Software Quality Attributes
The system must be scalable to accommodate a growing number of users and queries without compromising performance. It should be able to handle higher traffic loads by expanding server resources or optimizing processing capabilities. Reliability is crucial, as the chatbot needs to consistently provide accurate and relevant answers to user queries, ensuring a dependable experience. Additionally, the user interface must be designed with usability in mind, offering an intuitive and easy-to-navigate layout that allows users to quickly upload their podcasts, interact with the chatbot, and receive responses with minimal effort.
# 6. Other Requirements
Future updates will focus on maintaining the system's core objectives, including fast response times, security, and accessibility. Enhancements will ensure that queries continue to be answered in under 3 seconds and address emerging security threats. Updates will prioritize user data protection and ensure the system remains secure. Accessibility will be considered to ensure ease of use for all users, regardless of technical expertise. All updates will be carefully tested and documented to ensure smooth integration with the existing system.
# 7. Appendices
## **Appendix A: Glossary**
* AI Agent: The chatbot entities (Alpha and Beta) that generate discussions.

* Rate-Limiting: A security feature that limits the number of user requests to prevent abuse.

* WebSocket: A protocol enabling real-time communication between the frontend and backend.

Retrieval-Augmented Generation (RAG): A technique combining document retrieval and AI responses to provide accurate answers based on uploaded PDFs.  
LangChain: A framework for building applications with large language models, enabling efficient document parsing and NLP tasks.  
Docker: A platform for containerizing the chatbot application, ensuring consistent deployment across environments.  
Streamlit: A Python framework for creating the interactive user interface of the chatbot.  
NeMo Guardrails: A tool to enforce safety and interaction rules within the chatbot to ensure appropriate responses.  
Jupyter Notebook: An interactive environment for testing and documenting the chatbot’s features.  
DoS Protection: A feature limiting user queries to 10 per minute to protect against overload.  
Python: The primary programming language used to develop the chatbot, ideal for AI and web development.  
Visual Studio Code: The IDE used for writing and debugging the chatbot’s code.  
GitHub: A platform for version control, collaboration, and project management of the chatbot’s source code and documentation.

## **Appendix B: Analysis Models**
* Burp Suite, ZAP, and Docker Scout will be used for regular security audits.

* Performance testing will be conducted to ensure the chatbot can handle multiple concurrent users efficiently.

The CSUSB Study Podcast Assistant is designed to enhance student learning by providing quick, contextually accurate answers to questions based on uploaded podcast PDFs. It leverages Retrieval-Augmented Generation (RAG) to combine document retrieval with AI-driven responses, ensuring high accuracy. The system processes user queries with LangChain, facilitating natural language understanding and seamless interaction. FAISS ensures efficient retrieval of relevant content from the podcast, and ChatGPT generates detailed, context-sensitive answers, which are presented with citations for easy verification. 
NeMo Guardrails ensure that all interactions remain within safe and predefined boundaries, preventing inappropriate or irrelevant responses. Additionally, the chatbot includes a feedback system where users can rate responses, helping to fine-tune the accuracy of the AI model over time. The system maintains a quick response time of under 3 seconds, even under heavy load, and implements DoS Protection to prevent excessive queries from overwhelming the system. Security is prioritized through regular vulnerability checks using tools like Burp Suite, ZAP, and Docker Scout, ensuring the application complies with university data protection policies and maintains user privacy and system integrity.


## **Appendix C: Project Data**

The CSUSB Study Podcast Assistant tracks several key performance metrics to ensure optimal system operation and a positive user experience. chatbotResponseTime monitors the time it takes for the chatbot to generate an answer, aiming to keep responses under 3 seconds for efficiency. The system is designed to handle concurrentUsers, supporting up to 100 simultaneous users without performance issues. feedbackRating collects user opinions on the chatbot's accuracy and relevance, offering insights for improvement. DoSProtection ensures fair usage by limiting users to 10 queries per minute, preventing overload. citationList stores references to research papers used by the chatbot, guaranteeing reliable information sources, while userEngagement tracks interactions and satisfaction to further optimize the system's performance.