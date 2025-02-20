
# Low-fidelity prototype 
## Overveiw
The **CSUSB Podcast Chatbot** is an AI-powered tool designed to analyze podcast content efficiently. It utilizes **Natural Language Processing (NLP) and Machine Learning (ML)** to generate summaries, extract key themes, and perform sentiment analysis. Users can interact with the chatbot by uploading audio files or providing links to podcast episodes. The system processes the content and delivers structured insights, making information more accessible. This tool enhances **study efficiency, research productivity, and educational engagement**. By transforming audio content into readable and structured data, the chatbot supports students, educators, and researchers in their learning and analysis.
## Prototype UI Components
The **low-fidelity prototype** of the CSUSB Podcast Chatbot includes several key elements designed to facilitate user interaction and podcast analysis. The **chat interface** allows users to type queries, such as *"Could you please analyze this podcast for me?"*, and the chatbot responds by guiding them to upload an audio file or provide a link. The chatbot offers multiple **analysis options**, including **summary generation**, **key theme extraction**, and **sentiment analysis**, to help users gain insights from podcast content. Additionally, the UI presents **performance metrics** that evaluate the chatbot’s model, displaying **sensitivity (0.5), specificity (0.5), accuracy (0.5), precision (0.5), and F1 score (0.5)**. A **confusion matrix** further illustrates the model’s classification performance, showing predicted and actual values for both positive and negative classifications. Users can interact with the chatbot using **various controls**, such as the **upload button** to submit an audio file, the **submit button** to process their request, and the **reset button** to clear the chat interface. This prototype serves as the foundation for refining the chatbot’s functionality and improving its analytical capabilities.
## Functional Flow
The **user interaction** with the CSUSB Podcast Chatbot begins when a user initiates a conversation, prompting the chatbot to request an audio file upload or a link to a podcast episode. Once the user provides the required input, the **processing phase** begins, where the chatbot extracts audio data, transcribes the content, and applies **Natural Language Processing (NLP) techniques** to analyze the text. Finally, in the **analysis and output phase**, the chatbot generates a **summary**, identifies **key themes**, and conducts **sentiment analysis**, providing users with structured insights into the podcast content. This streamlined process enhances accessibility, allowing users to quickly understand and extract valuable information from podcast episodes.

![image](https://github.com/user-attachments/assets/55168a15-2f38-4f7d-b029-10e784d65016)


# Architecture Design
The **architecture design** of the CSUSB Podcast Chatbot consists of a **frontend and backend system** working together to process user queries and generate insightful responses. The **frontend** is built using **Streamlit**, which provides a user-friendly interface where users can enter prompts and receive responses. The communication between the frontend and backend is facilitated by **Socket.IO**, ensuring real-time data exchange. In the **backend**, the chatbot utilizes **LangChain**, a framework that orchestrates interactions between different components. It processes user input, retrieves relevant context using **FAISS/Scrapy**, and sends requests to the **LLM Llama 3** via the **Groq API**. The **LLM (Large Language Model) Llama 3** generates responses, which LangChain refines and sends back to the frontend. This architecture enables efficient **context retrieval, natural language understanding, and real-time interaction**, enhancing the chatbot’s ability to analyze podcasts and provide meaningful insights.
## Frontend (User Interaction Layer)
The frontend is implemented using Streamlit, a Python-based framework that provides a simple and interactive user interface for seamless communication with the chatbot. Users can enter their queries, such as requests for podcast analysis, and receive structured responses. The interface sends these prompts to the backend through Socket.IO, which facilitates real-time communication, ensuring a smooth and responsive experience.
## Backend (Processing and Response Generation)
The backend is responsible for processing user inputs, analyzing podcast data, and generating relevant responses. This involves multiple components working together:

### LangChain Framework

Acts as the core orchestration layer, managing interactions between different backend components.
Extracts relevant context from external data sources and structures the information for better processing.
### LLM (Large Language Model) – Llama 3

Uses the Groq API to process natural language queries and generate insightful responses.
Enhances the chatbot’s ability to summarize podcasts, extract key themes, and perform sentiment analysis.
### FAISS/Scrapy for Context Retrieval

FAISS (Facebook AI Similarity Search) helps in efficiently retrieving relevant podcast-related content from large datasets.
Scrapy, a web scraping framework, is used to extract useful information from external sources, enriching the chatbot’s contextual understanding.
## Overall Workflow
1.A user submits a query via the Streamlit-based interface.

2.The input is sent to the backend through Socket.IO for real-time processing. 

3.LangChain extracts relevant context and forwards the refined query to Llama 3 via the Groq API.

4.Llama 3 generates a response based on the processed information.

5.If additional context is needed, FAISS/Scrapy retrieves relevant data to enhance the response.

6.The final output is sent back to the frontend, where the user receives structured insights.
## Conclusion
This architecture ensures efficient real-time processing, context-aware responses, and seamless user interaction. By integrating NLP, machine learning, and retrieval-based search, the chatbot can analyze podcasts, extract key themes, and provide useful insights for students, educators, and researchers at CSUSB.

![Architecture diagram](https://github.com/user-attachments/assets/74a94c47-6438-4e8d-99c8-d25f99a2fe64)



