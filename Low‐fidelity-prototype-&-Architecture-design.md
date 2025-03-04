
# Low-fidelity prototype 
## 1.Overveiw
The CSUSB Study Podcast Assistant is an AI-driven tool designed to convert academic materials into engaging conversations. This system enhances the learning experience by generating question-and-answer dialogues based on uploaded PDF documents, such as research papers or textbook chapters.
The low-fidelity prototype serves as a simplified representation of the system's workflow, focusing on fundamental interactions without complex UI elements. It outlines how users interact with the assistant, how the system processes content, and how the generated conversations are presented.
## 2. System Workflow
### Step 1: User Uploads PDF
* User selects and uploads a PDF file containing study material.
* The file is processed through a basic UI upload interface.
### Step 2: PDF Processing
* The system extracts text from the document.
* Key concepts, topics, and themes are identified using Natural Language Processing (NLP).
* The extracted content is structured into question-answer pairs.
### Step 3: Dialogue Generation
* AI agent Alpha generates questions based on the document.
* AI agent Beta provides answers to Alpha’s questions.
* The conversation is structured in a coherent, interactive format.
### Step 4: User Reads the Generated Dialogue
* The AI-generated conversation is displayed in a simple text-based interface.
* Users can read the dialogue to gain a better understanding of the material.
* Additional features may include highlighting key points or suggesting related topics.
## 3. Wireframe Representation
* A basic wireframe consists of:

1. Upload Section: A button labeled "Upload PDF" for easy file selection.

2. Processing Status: A simple text-based indicator showing progress (e.g., "Processing...").

3. Conversation Output: A dialogue box displaying:

 * Alpha: Asks a question.

 * Beta: Provides an answer.

4. User Interaction: Options to upload a new file, refresh the dialogue, or adjust settings.
## 4. Conclusion
The CSUSB Study Podcast Assistant transforms academic texts into structured, question-answer dialogues, enhancing the learning process for students and researchers. By automating the conversion of study materials into interactive discussions, this tool provides an effective and engaging way to comprehend complex subjects. The low-fidelity prototype offers a foundational design that can be further expanded with advanced UI elements, customization features, and multi-user collaboration. As technology evolves, this system has the potential to revolutionize study methods, making learning more interactive, accessible, and efficient.




![image](https://github.com/user-attachments/assets/55168a15-2f38-4f7d-b029-10e784d65016)


# Architecture Design
The architecture design of the CSUSB Podcast Chatbot consists of a frontend and backend system working together to process user queries and generate insightful responses. The frontend is built using Streamlit, which provides a user-friendly interface where users can enter prompts and receive responses. The communication between the frontend and backend is facilitated by Socket.IO, ensuring real-time data exchange. In the backend, the chatbot utilizes LangChain, a framework that orchestrates interactions between different components. It processes user input, retrieves relevant context using FAISS/Scrapy, and sends requests to the LLM Llama 3 via the Groq API. The LLM (Large Language Model) Llama 3 generates responses, which LangChain refines and sends back to the frontend. This architecture enables efficient context retrieval, natural language understanding, and real-time interaction, enhancing the chatbot’s ability to analyze podcasts and provide meaningful insights.
## Frontend (User Interaction Layer)
The green section on the left represents the frontend, which includes:

1. User Input - The user interacts with the system by:
  * Uploading a PDF file.
  * Providing a prompt (if needed).
2. File Uploading & Text Extraction - The system processes the uploaded PDF to:
  * Extract text.
  * Identify key concepts and themes.
3. Streamlit (UI Framework) - Handles communication between the user and the backend, ensuring smooth interaction.
## Backend (Processing and Response Generation)
The red section on the right represents the backend, which includes:

1. Socket.IO - Facilitates real-time communication between frontend and backend.
2. LangChain - Processes the extracted text and prepares an interactive conversation.
3. LLM (Large Language Model, e.g., Lama3) - Generates AI-driven responses for the dialogue.
4. FAISS/Scrapy (Knowledge Retrieval) - Retrieves additional contextual information if needed.

## Conclusion
This architecture ensures:

* Real-time processing of uploaded study materials.
* Context-aware question-answer responses between AI agents (Alpha and Beta).
* Seamless interaction for users to engage with the AI-generated dialogue.

![Architecture Diagram(SE)](https://github.com/user-attachments/assets/1d9351c3-9f43-4a5a-9cf3-291ca03e6781)


