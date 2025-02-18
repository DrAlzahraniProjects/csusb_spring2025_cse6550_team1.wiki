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
## 3.4 Communication Interfaces
In the CSUSB Study Podcast Assistant, communication between the frontend and backend will be facilitated through **HTTP/S**, ensuring secure and reliable data transmission. This will allow users to upload podcast PDFs and send queries to the backend for processing. The system’s real-time chat functionality will be supported by **WebSockets**, enabling instantaneous communication between the user and the chatbot. WebSockets will provide a persistent connection, allowing the chatbot to send responses to users without the need to refresh the page, enhancing the user experience by providing immediate feedback. This combination of HTTP/S for file uploads and secure communication, along with WebSockets for real-time interaction, ensures efficient and smooth operation of the system. The use of these technologies will also help maintain a high level of performance and scalability, even under heavy user loads.

# 4. System Features
## 4.1 System Feature 1: Query Answering
The **Query Answering** feature of the CSUSB Study Podcast Assistant allows users to ask questions related to the content of the uploaded podcast. Once the user uploads a podcast in PDF format (with a maximum size of 10MB), the system processes and parses the content using natural language processing techniques. The chatbot then generates contextually relevant answers based on the parsed data, ensuring that the responses are directly tied to the podcast content. This process is designed to provide users with answers in less than 3 seconds, ensuring a fast and seamless experience. The feature aims to assist users by providing accurate, immediate responses to their inquiries, making it a vital tool for enhancing the learning experience with study podcasts.

## 4.2 System Feature 2: Feedback Mechanism
The **Feedback Mechanism** feature allows users to rate the accuracy of the chatbot’s responses as either "Right" or "Wrong." After receiving an answer to their query, users can provide immediate feedback on whether the response accurately addressed their question. This rating system helps evaluate the system's performance, providing valuable insights into its strengths and areas for improvement. The feedback collected from users will be used to refine and enhance the system over time, enabling the chatbot to provide more accurate and contextually relevant answers. This feature plays a key role in continually optimizing the chatbot’s functionality and responsiveness, ultimately improving the user experience.
# 5. Other Nonfunctional Requirements
## 5.1 Performance Requirements
The system will validate uploaded podcast files to ensure they meet format and content standards, checking for proper PDF structure and relevant text data. Files larger than 10MB will be rejected to maintain performance. Additionally, rate-limiting will be implemented to prevent overload, restricting users to 10 questions per minute. If the limit is exceeded, users will receive an error message prompting them to wait before asking more questions. These measures ensure system stability, data integrity, and fair usage.

## 5.2 Safety Requirements
The system will implement robust checks to ensure that uploaded files meet the necessary content and format requirements before they are accepted. Each file will undergo a validation process to verify that it is in the correct PDF format and does not contain any non-textual content, such as images or corrupted data, that could disrupt the chatbot’s ability to process the information. Additionally, files exceeding the 10MB size limit will be automatically rejected to prevent overloading the system’s storage capacity. To maintain system stability and prevent overload, rate-limiting will also be enforced. Users will be limited to a maximum of 10 questions per minute, ensuring fair usage and allowing the system to handle multiple users simultaneously without degradation in performance. If a user exceeds this limit, an error message will prompt them to wait before submitting more queries. These measures ensure that the system remains efficient, secure, and responsive at all times.

## 5.3 Security Requirement
The system will employ secure authentication mechanisms to ensure only authorized users can access the chatbot. HTTPS will be used to protect data during transmission. To prevent DoS attacks, the system will monitor traffic patterns and implement rate-limiting measures. Users will be restricted to a certain number of queries per minute to avoid overload. These measures will ensure system security, data integrity, and availability.
## 5.4 Software Quality Attributes
The system must be scalable to accommodate a growing number of users and queries without compromising performance. It should be able to handle higher traffic loads by expanding server resources or optimizing processing capabilities. Reliability is crucial, as the chatbot needs to consistently provide accurate and relevant answers to user queries, ensuring a dependable experience. Additionally, the user interface must be designed with usability in mind, offering an intuitive and easy-to-navigate layout that allows users to quickly upload their podcasts, interact with the chatbot, and receive responses with minimal effort.
# 6. Other Requirements
Future updates will focus on maintaining the system's core objectives, including fast response times, security, and accessibility. Enhancements will ensure that queries continue to be answered in under 3 seconds and address emerging security threats. Updates will prioritize user data protection and ensure the system remains secure. Accessibility will be considered to ensure ease of use for all users, regardless of technical expertise. All updates will be carefully tested and documented to ensure smooth integration with the existing system.
# 7. Appendices
## **Appendix A: Glossary**

**Retrieval-Augmented Generation (RAG):** A technique that combines document retrieval with AI-generated responses to answer user queries by leveraging existing documents. This method enhances the chatbot's ability to answer specific queries accurately based on the content of uploaded PDFs.

**LangChain:** A powerful framework for building applications that interact with large language models like ChatGPT. LangChain enhances the chatbot’s capabilities by providing efficient document parsing and NLP tools to generate relevant answers based on the podcast content.

**Docker:** A containerization platform that ensures seamless deployment of the chatbot application by packaging the system, its dependencies, and configurations into portable containers. Docker simplifies the deployment process and ensures the application runs consistently across different environments.

**Streamlit:** A Python-based framework for creating interactive web applications. It is used to build the user-friendly interface of the CSUSB Study Podcast Assistant, allowing users to upload podcast PDFs and interact with the chatbot effectively.

**NeMo Guardrails:** A safety tool designed to enforce predefined interaction and safety rules within the chatbot system. It ensures that user interactions follow established protocols, maintaining the integrity and appropriateness of the responses generated.

**Jupyter Notebook:** An interactive development environment that supports live code, visualizations, and documentation. Developers use Jupyter Notebook for testing and documenting the chatbot’s features, ensuring that each functionality is properly validated.

**DoS Protection:** Denial-of-Service (DoS) protection is implemented to prevent the system from being overloaded by excessive queries. It restricts users to a maximum of 10 questions per minute to maintain system stability and performance.

**Python:** The primary programming language used for building the CSUSB Study Podcast Assistant. Python is known for its versatility and wide support in AI, machine learning, and web development, making it the ideal language for this project.

**Visual Studio Code:** The Integrated Development Environment (IDE) used for writing and debugging the chatbot’s code. It offers features such as version control, code completion, and debugging tools, which streamline the development process.

**GitHub:** A version control platform that serves as the repository for the chatbot’s source code, documentation, and resources. GitHub is used for collaboration, managing project workflows, and tracking issues and pull requests.

---

## **Appendix B: Analysis Models**

The CSUSB Study Podcast Assistant employs a modular architecture, combining advanced AI techniques and document retrieval to provide relevant answers to user queries. The system utilizes a **Retrieval-Augmented Generation (RAG)** architecture, which first retrieves the relevant content from the uploaded podcast PDF and then generates AI-based responses. 

When a user asks a question, the system processes the input using **LangChain**, which facilitates NLP tasks like parsing and understanding the query. The relevant content from the podcast is then retrieved using **FAISS**, a vector database, to ensure that the response is contextually accurate and precise. The system generates the final answer using a large language model like **ChatGPT**, which is then displayed to the user along with citations and highlighted sections from the podcast.

**NeMo Guardrails** ensures that the chatbot operates within predefined safety parameters, filtering out inappropriate or irrelevant responses. A feedback mechanism is also integrated into the system, allowing users to rate answers as “correct” or “incorrect,” which helps the system improve over time. 

To ensure consistent performance, the system constantly monitors **response times**, aiming to provide answers in under 3 seconds, even during periods of high demand. Additionally, the system enforces **DoS Protection** to prevent abuse by limiting the number of queries a user can submit within a minute. Tools like **Burp Suite**, **Zed Attack Proxy (ZAP)**, and **Docker Scout** are used to regularly check for security vulnerabilities and ensure that the system complies with university data protection policies.

---

## **Appendix C: Project Data**

The CSUSB Study Podcast Assistant tracks a variety of key performance metrics to ensure the system is operating efficiently and providing a positive user experience:

- **chatbotResponseTime:** This metric tracks the response speed of the chatbot, with a target of providing answers in under 3 seconds to ensure a smooth user experience.
  
- **concurrentUsers:** The system can handle up to 100 users simultaneously without performance degradation, ensuring that users can interact with the chatbot without delays.

- **feedbackRating:** This metric collects user feedback on the accuracy and relevance of the chatbot’s responses, providing valuable insights for system improvement.

- **DoSProtection:** The system enforces rate-limiting by tracking the number of queries submitted by a user within a short time period. If a user exceeds the limit of 10 questions per minute, they are temporarily restricted from submitting more queries.

- **citationList:** This metric stores a list of research paper citations that the chatbot references when answering questions, ensuring that the information provided is properly sourced and reliable.

- **userEngagement:** This metric tracks user interactions, including the number of questions asked and user satisfaction ratings, enabling ongoing analysis to optimize the system’s performance and enhance the user experience.