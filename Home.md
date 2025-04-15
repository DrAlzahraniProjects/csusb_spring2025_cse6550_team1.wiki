# CSUSB Study Podcast Assistant Chatbot 
 * ## Project Overview

     The CSUSB Study Podcast Assistant is an AI-driven tool that transforms academic PDFs into engaging podcast-style discussions. It utilizes LangChain and FAISS for document retrieval, Llama 3 (via Groq API) for conversation generation, and WebSockets (Socket.IO) for real-time interaction. Two AI agents, Alpha and Beta, analyze and discuss the uploaded content, enhancing learning through dynamic dialogue. The system is Dockerized for deployment on the CSE department web server (team1s25) and incorporates security measures like DoS protection and vulnerability scanning. Designed for efficiency, it delivers accurate, real-time responses in under three seconds

 * ## Key Features
  * A Retrieval-Augmented Generation (RAG) chatbot with document handling capabilities.

  * Leverages LangChain, FAISS, and Llama 3 for efficient operation.

  * Delivers responses with relevant citations and highlighted sections from the documents.

  * Integrates security features such as DoS protection and vulnerability scanning to ensure robustness.

  * Fully Dockerized to enable easy deployment and scalability.

* ## Technologies Used

 * Python, Streamlit, Docker, LangChain, FAISS, Llama 3, Scrapy

 * Security Tools: Burp Suite Community Edition (BSCE), Zed Attack Proxy (ZAP), Docker Scout

 * Real-time Communication (for podcast bot only): WebSockets (using Socket.IO with Node.js)

* ## Questions the bot can not answer:
 * Who is the current president of CSUSB?

   The bot can not answer this question because of its knowledge cutoff point but it does suggest to search for the CSUSB website for the most current info 
 * What is the deadline to apply to CSUSB for Fall 2025?

   The bot could not answer the question but did suggest visiting the CSUSB website and admissions office to be more specific it also stated its 
   knowledge cutoff as a reason as well. 
* When do I need to submit my paper for my CSE 6550 class?

   The bot could not answer the question stating that it was a large language model and also did not have class-specific data. It did suggest to visit the course syllabus and contact the professor in order to receive the most up to date information. 

* When will a CSUSB podcast workshop be held?

   The bot could not answer the question stating that it does not have real-time access to specific events information for CSUSB, but it did suggest checking the CSUSB website and also gave other options to locate that information.

* When is the next CSUSB Podcast class open?

   The bot could not answer the question stating that it does not have real-time access to specific course schedules for CSUSB classes, but it did suggest checking the CSUSB course catalog website and also gave other options like the CSUSB registrar office as well. 

* ## Questions it can answer:
* What CSUSB class assist with creating a podcast?

   The bot could answer the question and recommend classes for the user to take in order to assist with creating a podcast, it also recommended to check out the course catalog.
* What do I need to start a podcast?

   The bot could answer the question and gave a detailed list of equipment, software, and other requirements to start a podcast. Within the list it also gave the user some choices for different requirements.  
* What is the best mic to start a podcast?

   The bot could answer the question and gave a detailed list of microphones that can be used to start a podcast. It also sorted the list based on budget and preferences.
* What is the best way to format a podcast?

   The bot could answer the question and gave a detailed summary of ways to format a podcast. The bot was also helpful in labeling all the different sections in the summary and also gave a time frame that the user could take to complete the section.  
* Where can I upload my podcast for listening?

   The bot could answer the question and gave a detailed list of sites and places where the user could upload their podcast. The bot also gave a summary on what each site offers in terms of podcasts, while also stating some requirements and preferences for the user to follow.

# Project File & Directory Overview

This document provides an overview of the project structure and the files used within.

## File/Folder Descriptions<html>

|File/Folder| Description |
|----------------|--------|
|streamlit|	Sets the maximum file upload size in Streamlit to 10MB.|
|logo|	Implementing a text-based dialogue between two AI agents: Alpha and Beta.|
|Dockerfile|	To deploy a Streamlit app with Apache proxy support and TTS dependencies on port 2501.|
|README.md|	Markdown document that outlines the project details, installation steps, and how to operate the application.|
|app.py	|       Main Streamlit application script for managing PDF uploads, AI podcast dialogue, TTS playback, and chatbot interactions.|
|docker-clean.sh|	Clean up unused Docker images and containers.|
|docker-launch.sh|	Shell script that builds, cleans up, and runs a Docker container with API key and port configurations.|
|progress.md|	It defines the contribution for project of each team members for that week.|
|requirements.txt|	List of required Python packages — used for setting up the environment via pip.|

***



 * ## Repository
   [csusb_spring2025_cse6550_team1](https://github.com/DrAlzahraniProjects/csusb_spring2025_cse6550_team1)
> 